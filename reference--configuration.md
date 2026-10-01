# Configuration
Active contributors: Logani Bangun

## Purpose

JobSSS is configured almost entirely by two things: the `PLUGIN_DATA` directory the host provides, and the local CLI flags on `bin/jobsss`. There are no config files, no API keys, and no user settings inside the plugin tree — every durable setting and all state live under `PLUGIN_DATA`. This page lists the complete command surface, every environment variable the runtime actually reads, how the MCP manifest is launched, and what the source runtime requires versus the standalone release binary.

## CLI surface

All commands route through `runCli` in `src/cli.js`, shared verbatim by the source launcher and the standalone release binary, so both behave identically. `--help`/`-h` prints the full usage and `--version`/`-V` prints the product version.

| Command | Flags | What it does |
| --- | --- | --- |
| `jobsss mcp` | `--data <dir>` (or `--data=<dir>`, or `PLUGIN_DATA`) | Start the stdio JSON-RPC MCP server against one data directory (`src/mcp.js` `runFromArgv`). |
| `jobsss doctor` | `--data <dir>` (or `PLUGIN_DATA`) | Diagnose the runtime and data directory: writability, store health, schema support, and the resume renderer capability (`src/domain.js` `doctor`). |
| `jobsss start` | `--data <dir>` (or `PLUGIN_DATA`), optional `expectedRevision` | Initialize or migrate versioned durable state; reports `migrated` only when a legacy schema was actually upgraded. |
| `jobsss release` | `--out <absdir>`, `--target <id>`, optional `--node-binary <path>` | Build a deterministic standalone release. Targets: `current-host`, `linux-x64`, `linux-arm64`, `darwin-x64`, `darwin-arm64`, `win-x64`. Build-only. |
| `jobsss evidence` | `--out <file>`, requires `JOBSSS_NATIVE_CACHE` | Regenerate the canonical native-format evidence artifact from pinned inputs. Build/test-only. |
| `jobsss compat-probe` | `--client <pi\|omp\|codex\|hermes\|claude> --config-dir <temp> --plugin-root <plugin>` | Probe one client in an isolated temporary configuration and print `verified`/`unverified` JSON. |
| `jobsss decide` | `--data <dir> --list`, or `--action <action> --id <id> --revision <n> --content-hash <sha256>`; `decide --help` | Human-only authority surface, never available to MCP. A decision binds to the exact entity id, integer revision, and lowercase SHA-256 content hash (`src/authority.js`). |

`doctor` and `start` exit with an error when neither `--data` nor `PLUGIN_DATA` is set. `decide` requires `--action`, `--id`, `--revision`, and `--content-hash` together; a mismatch is a typed `stale_revision` / `content_hash_mismatch` conflict that persists nothing.

## Environment variables

Only these variables are read by the runtime, and each is listed with the code that reads it. Nothing else is honored.

| Variable | Read by | Scope | Meaning |
| --- | --- | --- | --- |
| `PLUGIN_DATA` | `src/cli.js` (doctor/start), `src/mcp.js` (`parseDataDir`) | Runtime | Fallback data directory when `--data` is absent. The host provides it; all durable state lives only under this root. |
| `JOBSSS_RESUME_BROWSER` | `src/resume-browser.js` (`detectResumeRenderer`) | Runtime, optional | Explicit path to a local Chrome/Edge executable for resume PDF printing. When unset, known per-platform install locations are probed. `doctor.resumeRenderer` reports the capability. |
| `JOBSSS_NATIVE_CACHE` | `src/evidence.js` (`evidenceCommand`), `src/packaging.js` (`nativeToolCacheDir`) | Build/test only | Caller-selected absolute cache directory for the evidence command (required there, and must sit outside the repository). For release builds, unset means the default `os.tmpdir()/jobsss-native-gate-cache`. |
| `JOBSSS_PYTHON` | `src/evidence.js` (`inspect`) | Build/test only | Python interpreter used to run the independent native-format validators; defaults to `python3`. Never read at runtime. |
| `JOBSSS_PDF_ENGINE` | `src/resume-latex.js` (`renderLatexPdf`) | Runtime, optional | Set to `native` to skip the optional tectonic LaTeX path for non-resume PDFs. |
| `JOBSSS_TEX_LOG` | `src/resume-latex.js` | Runtime, optional | File path to write the tectonic LaTeX error log when an optional LaTeX render fails. |

(`JOBSSS_TEST_DATA` also appears in `tests/` as a temp-directory root; it is test-harness-only and not part of the product runtime.)

## MCP manifest and plugin metadata

`mcp.json` declares one stdio server:

```json
"jobsss": {
  "type": "stdio",
  "command": "./bin/jobsss",
  "args": ["mcp", "--data", "${PLUGIN_DATA}"]
}
```

The `${PLUGIN_DATA}` token is substituted by the Agent Plugins host at launch with the per-plugin data directory it provides; the substitution is a host responsibility, and the effective command is exactly `./bin/jobsss mcp --data <resolved-dir>`. `plugin.json` carries only plugin metadata — name `jobsss`, version, description, MIT license, keywords — and no runtime configuration. Because `ensureDataDir` (`src/store.js`) rejects any data directory inside the installed plugin root (`unsafe_data_dir`), the resolved `PLUGIN_DATA` must be outside the plugin tree.

## State folder layout under PLUGIN_DATA

`ensureDataDir` creates the root on demand. After the first commit, the layout is:

| Path | Written by | Role |
| --- | --- | --- |
| `store.json` | `src/store.js` | Canonical versioned store (schema 2); the last file renamed in a commit, acting as the logical commit point. |
| `jobsss.lock` | `src/store.js` | Exclusive write lock holding a live PID; a live foreign PID rejects concurrent writers (`store_locked`). |
| `projections/state.json`, `profiles.json`, `proof-points.json`, `jobs.json`, `applications.json`, `review.json`, `searches.json`, `tasks.json`, `contacts.json`, `network.json`, `interviews.json`, `audit.md` | `src/store.js` | Secret-redacted aggregate mirrors regenerated from committed state; `profiles.json` never contains raw resume text. |
| `jobs/<jobId>/job.json` | `src/store.js` | Indexed job projection, only for explicitly acted-on jobs (an untracked discovery gets no folder). |
| `jobs/<jobId>/posting.md`, `application.json`, `questions.md` | `src/store.js` | Verbatim posting and Greenhouse application detail when the job carries them. |
| `applications/<jobId>/application.json` | `src/store.js` | Indexed local application projection. |
| `profiles/<profileId>/profile.md`, `tracker.md` | `src/projection.js` | Deterministic profile and tracker Markdown. |
| `applications/<jobId>/application.md`, `resume.md`, `cover-letter.md` | `src/projection.js` | Application packet and approved-for-review draft materials. |
| `applications/<jobId>/contacts/<contactKey>.md` | `src/projection.js` | Contact evidence or structured miss record. |
| `document-<sha256>.pdf` | `src/documents.js` (`exportPdf`) | Rendered PDFs, content-addressed by SHA-256, written with mode 0600. |

All of these paths are confined beneath the real (non-symlinked) `PLUGIN_DATA` root; a symlinked or escaping projection target rejects the whole transaction before anything is written. See [Persistence](systems--persistence) for the transaction mechanics.

## Source runtime versus standalone release

- **Source mode** runs from a checkout: `bin/jobsss` is a Node script (`#!/usr/bin/env node`) that imports `src/cli.js`. It requires Node >= 22 on `PATH` (enforced by `package.json` `engines`), and works from the repository root with the bundled `src/` tree beside it.
- **Standalone release** is a single executable built by `src/release.js` via Node single-executable-application injection (`src/sea-build.js`, `src/packaging.js`). The runtime is embedded in the binary — `src/cli.js` detects it through the `__sea` standalone sentinel and derives its root from the binary's own location — so no Node on `PATH` is needed at runtime. Builds produced from cross-built official inputs or unavailable hosts are labeled `unverified` in `release-manifest.json`, never `verified`.
- **Both modes** need a writable `PLUGIN_DATA` outside the plugin directory, need no API keys, and never resolve or spawn JobOS.
- **Build/test-only extras**: `release` and `evidence` additionally use network downloads and pinned native tooling (see [Dependencies](reference--dependencies)), and the acceptance validators need `python3` (or `JOBSSS_PYTHON`). None of that is present at runtime.

## Key source files

| Path | Why it matters |
| --- | --- |
| `src/cli.js` | Command routing, help text, flags; shared by source and standalone runtimes. |
| `src/mcp.js` | MCP server startup, `--data`/`PLUGIN_DATA` resolution, tool schemas. |
| `src/store.js` | `ensureDataDir` confinement, lock file, commit transaction, projection writes. |
| `src/domain.js` | `doctor` and `start` command behavior and schema diagnostics. |
| `src/resume-browser.js` | Chrome/Edge detection (`JOBSSS_RESUME_BROWSER`) and the resume print adapter. |
| `src/resume-latex.js` | Optional tectonic path and its `JOBSSS_PDF_ENGINE`/`JOBSSS_TEX_LOG` handling. |
| `src/evidence.js` | Evidence command and its `JOBSSS_NATIVE_CACHE`/`JOBSSS_PYTHON` requirements. |
| `mcp.json`, `plugin.json` | The launch manifest and plugin metadata. |

## Related pages

- [Data models](reference--data-models)
- [Dependencies](reference--dependencies)
- [Getting started](overview--getting-started)
- [MCP server](systems--mcp-server)
- [Authority](systems--authority)
- [Persistence](systems--persistence)
