# Tooling
Active contributors: Logani Bangun

## Purpose

JobSSS needs very little tooling, and most of what it needs is not needed to run it. The runtime is Node 22+ with zero npm dependencies; `python3`, `git`, `curl`, `tar`, and `unzip` appear only in specific build, release, evidence, or probe paths. This page lists what each tool is for, the exact commands, and the boundary each command stays inside.

## Runtime requirements

| Tool | Version | Needed for | Not needed for |
| --- | --- | --- | --- |
| Node.js | 22 or newer (`engines.node >= 22` in `package.json`) | Every command: the launcher, the MCP stdio server, the release builder, the evidence runner, and the compat probes. | Nothing. There is no Node-free path in source mode. |
| npm | bundled with Node | Only the optional global install and `npx` packaging routes described in `INSTALL.md`. | Running or testing the checkout; there is no `npm install`, no dependency tree, and no test script. |
| A local Chrome or Edge executable | any current build | Resume PDF export only, via `src/resume-browser.js`. | Every other workflow. `doctor` reports the capability as `resumeRenderer`. |
| Bash (or an equivalent shell) | any | The commands on this page and in `AGENTS.md`. | The runtime itself, which the host launches directly. |

There are no npm dependencies by design. `package.json` declares only `"type": "module"`, `engines`, and a `bin` entry. A change that adds a dependency is a change to the product's deployment contract, not a routine fix.

## Build- and test-only tools

These are never required at runtime. They are needed to accept a release or a native change.

| Tool | Role | Where it is pinned |
| --- | --- | --- |
| `python3` | Runs `scripts/native-validator.py`, the independent structural inspector for Mach-O and PE output. `JOBSSS_PYTHON` overrides the interpreter. | Invoked by `src/evidence.js`; CI installs Python 3.12. |
| `pefile`, `macholib`, `altgraph` | The Python libraries that inspector imports. Downloaded as checksum-pinned wheels into `JOBSSS_NATIVE_CACHE`, never committed and never installed into the repository. | `validators` in `src/packaging.lock.json` |
| postject | The SEA payload injector (`1.0.0-alpha.6` in the current lock). Downloaded into the native cache by the release and evidence paths. | `tool` in `src/packaging.lock.json` |
| `git` | Used by `scripts/build-install-surfaces.mjs --refresh` (`git ls-remote`), by `scripts/build-codex-pack.mjs` (pinned-checkout verification with `git rev-parse HEAD`), and by normal repository work. | — |
| `curl`, `tar`, `unzip` | Used by the evidence command to fetch and unpack pinned Node archives and validator wheels into the native cache. | — |

## Build scripts

All four live in `scripts/` and run directly with `node`; none of them needs a package install.

### `scripts/build-agent-plugin.mjs`

Mirrors the canonical root into the thin install package at `agent-plugin/`: `bin/`, `src/`, `skills/`, plus `package.json`, `plugin.json`, and `mcp.json`. It is a byte-for-byte mirror, refuses symlinks, and is verified by `tests/agent-plugin-parity.test.mjs`.

```bash
node scripts/build-agent-plugin.mjs            # rewrite agent-plugin/
node scripts/build-agent-plugin.mjs --check    # report drift, write nothing, exit 1 on drift
```

### `scripts/build-install-surfaces.mjs`

Renders every host install surface from `compat/install-pins.json`, the single source for the reviewed trio. Outputs are `compat/hermes/find-people.pack.yaml` and `.agents/plugins/marketplace.json`. Only exact 40-character commits are accepted.

```bash
node scripts/build-install-surfaces.mjs            # rewrite the generated surfaces
node scripts/build-install-surfaces.mjs --check    # report drift, write nothing, exit 1 on drift
node scripts/build-install-surfaces.mjs --refresh  # advance pins to default-branch heads, then rewrite
```

`--refresh` is the only command in the repository that advances a pin, and it is deliberate: it resolves each pinned repository's default-branch head, rewrites the pins file, and rewrites the surfaces. Review the new refs, then re-run the acceptance checks before committing. Do not run it as a side effect of another change.

### `scripts/build-codex-pack.mjs`

Builds the deterministic Codex aggregate at `codex-pack/job-search-stack/` from three pinned products, hashing every mirrored file into `provenance.json`. A build requires the companion checkout directories and verifies each one's `HEAD` against its pin before copying anything.

```bash
node scripts/build-codex-pack.mjs --people-finder <dir> --contact-brief <dir>
node scripts/build-codex-pack.mjs --check
```

The companion directories can also come from `PEOPLE_FINDER_SOURCE` and `CONTACT_BRIEF_SOURCE`. The `--check` path needs neither: it re-inventories the pack and compares it with `provenance.json` and the pins, and it is what CI runs.

### `scripts/native-validator.py`

An independent, read-only structural inspector used by the evidence path and by the native tests. It imports only the pinned libraries, writes nothing into the repository, emits sorted JSON, and is invoked as `python3 -B scripts/native-validator.py <macho|pe> <file>` with `PYTHONPATH` pointing at the extracted validators. It is deliberately outside `src/`: native inspection is a validation concern, not runtime behavior.

## Product commands

### `release`

```bash
./bin/jobsss release --out <absolute dir> --target <current-host|linux-x64|linux-arm64|darwin-x64|darwin-arm64|win-x64> [--node-binary <path>]
```

Builds a deterministic standalone runtime. Repeated builds of the same target are byte-identical, and no Node is needed to run the result.

Safety boundaries:

- `--node-binary` accepts only the checksum-pinned official Node executable recorded for that target in `src/packaging.lock.json`; the exact `executableSha256` is enforced before injection. Synthetic fixtures never reach this command.
- Output goes only to the caller-supplied `--out` directory, plus the gitignored scratch directory used for the SEA blob. Nothing is written into the plugin tree.
- Symlinks in the copied tree abort the build with `unsafe_release_path`.
- A target is labeled `verified` only when it was built from a real matching host executable and exercised on that host. Cross-built targets are labeled `unverified`; structural validation is never platform verification.
- Windows output is staged unsigned and must be re-signed on a matching Windows host.

### `evidence`

```bash
JOBSSS_NATIVE_CACHE=<empty absolute external dir> ./bin/jobsss evidence --out "$(pwd)/evidence/native-validation.json"
```

Regenerates the canonical native evidence for the Darwin and Windows targets, downloading only the locked inputs into the caller-selected cache.

Safety boundaries:

- `JOBSSS_NATIVE_CACHE` must be an absolute directory outside the repository; a relative path or a path inside the plugin tree is refused before any download.
- Every downloaded byte is verified against the SHA-256 recorded in `src/packaging.lock.json`; a mismatch aborts.
- Nothing is written into the plugin tree except the `--out` file, which you choose explicitly.
- Determinism is a requirement, not a nicety: gate B67 requires two fresh processes with separate empty caches to emit byte-identical JSON matching the committed artifact.

### `compat-probe`

```bash
./bin/jobsss compat-probe --client <pi|omp|codex|hermes|claude> --config-dir <temp dir> --plugin-root .
```

Probes one client in isolated temporary configuration and prints a JSON payload whose `status` is `verified` or `unverified`.

Safety boundaries:

- The client list is frozen in `COMPAT_CLIENTS`; any other value is rejected.
- All configuration is confined to `--config-dir`: `HOME`, `XDG`, and per-client home overrides. Real client profiles are never read or written.
- `verified` is claimed only after a real isolated launch; an unavailable client binary yields `unverified` with an exact reason. Usage errors exit 2; a probe that produces a payload always exits 0.

### Direct CLI shims

`doctor` and `start` are also reachable directly, which is what manual smoke checks and the release binary use:

```bash
node bin/jobsss doctor --data <absolute dir>
node bin/jobsss start  --data <absolute dir>
```

Both require `--data <dir>` or `PLUGIN_DATA`. `jobsss decide` is the trusted human-only authority surface and is intentionally not reachable through MCP; see [Authority](systems--authority).

## Environment inputs

| Variable | Used by | Notes |
| --- | --- | --- |
| `PLUGIN_DATA` | The MCP server and every direct command | The only durable state root. `--data` takes precedence. |
| `JOBSSS_RESUME_BROWSER` | `src/resume-browser.js` | Points at a local Chrome/Edge executable when detection fails. |
| `JOBSSS_NATIVE_CACHE` | `src/evidence.js`, `src/packaging.js` | Absolute external cache for pinned downloads. |
| `JOBSSS_PYTHON` | `src/evidence.js` | Overrides `python3` for the independent native validator. |
| `PEOPLE_FINDER_SOURCE`, `CONTACT_BRIEF_SOURCE` | `scripts/build-codex-pack.mjs` | Companion checkout directories for a pack build. |
| `PYTHON` | the generated Codex pack launcher | Optional interpreter override for the companion Python skill. |

## Key source files

| Path | Role |
| --- | --- |
| `package.json` | `"type": "module"`, `engines.node >= 22`, the `bin` entry, and the absence of dependencies. |
| `bin/jobsss` | Launcher that runs `src/cli.js` with the caller's arguments. |
| `src/cli.js` | `runCli` dispatch, help text, and the exit codes each command uses. |
| `scripts/build-agent-plugin.mjs` | `agent-plugin/` mirror builder and drift check. |
| `scripts/build-install-surfaces.mjs` | Pins reader, surface renderer, drift check, and `--refresh`. |
| `scripts/build-codex-pack.mjs` | Codex pack builder, pinned-checkout enforcement, provenance inventory. |
| `scripts/native-validator.py` | Independent Mach-O and PE inspector (build/test only). |
| `src/release.js` | `releaseCommand`, target resolution, pinned-input enforcement. |
| `src/packaging.js` | `TARGETS`, `officialNodePin`, `injectSeaPayload`, `nativeToolCacheDir`, `acquirePostject`. |
| `src/packaging.lock.json` | Node version, postject pin, official Node inputs, validator pins. |
| `src/evidence.js` | `evidenceCommand` and its cache, checksum, and path rules. |
| `src/compat-probe.js` | `COMPAT_CLIENTS` and the isolated probe runner. |
| `.github/workflows/ci.yml` | Which of these tools each CI job installs and runs. |

Related pages: [Development workflow](how-to-contribute--development-workflow), [Testing](how-to-contribute--testing), [Debugging](how-to-contribute--debugging), [Patterns and conventions](how-to-contribute--patterns-and-conventions), [Packaging and release](systems--packaging-and-release), [Compat and install surfaces](systems--compat-and-install-surfaces).
