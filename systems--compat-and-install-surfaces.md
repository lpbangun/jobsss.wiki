# Compat and install surfaces
Active contributors: Logani Bangun

## Purpose

JobSSS has one canonical portable plugin at the repository root. Compatibility adapters and install surfaces point to that plugin or to reviewed companion products; they do not duplicate runtime behavior or become a runtime dependency. The reviewed family is JobSSS, people-finder, and contact-brief.

## Key abstractions

| Abstraction | Location | Rule |
| --- | --- | --- |
| Canonical plugin | `/plugin.json`, `/mcp.json`, `/bin/jobsss`, `/src/`, `/skills/jobsss/` | Product behavior lives here. |
| Compatibility contract | `/compat/README.md`, `/compat/matrix.json` | The matrix records client evidence and is the source for client-status claims. |
| Reviewed trio pins | `/compat/install-pins.json` | Schema version 1; `find-people-stack` pins all three products to exact 40-character commits. JobSSS uses the generated `agent-plugin` subdirectory. |
| Generated surfaces | `/compat/hermes/find-people.pack.yaml`, `/.agents/plugins/marketplace.json` | Metadata-only installer pointers generated from the pins. |
| Host packages | `/agent-plugin/`, `/codex-pack/job-search-stack/` | Generated mirrors or adapters, never competing sources of truth. |

`/compat/matrix.json` uses `jobsss-compat-matrix/v1`. It names pi, omp, Codex, Hermes, and Claude, with a status, loading mechanism, and observed version string. Version strings are availability observations only, not integration proof. The current matrix says pi is **unverified** (`native-skills`, 0.85.1): stock Pi has no documented native stdio MCP host. omp is **unverified** (`unknown`, 18.0.4): no MCP/plugin subcommand or documented Agent Plugin loader was established. Codex is **unverified** (`native`, 0.153.4) for the isolated probe because provider authentication is deliberately blank, so a live tool exchange was not proven. Hermes is **verified** (`native`, 0.21.0) by an isolated launch and tool discovery. Claude is **unverified** (`native`, historical 2.1.222 observation) because its executable is absent on this host.

The Codex aggregate pack has separately been verified on Windows through installation, activation, MCP handshake, and a state-changing workflow. That result does not change the matrix's narrower unauthenticated `compat-probe` status.

## How it works

```mermaid
flowchart LR
  pins["/compat/install-pins.json<br/>three exact commits"] --> surfaces["scripts/build-install-surfaces.mjs"]
  pins --> codex["scripts/build-codex-pack.mjs"]
  root["canonical root plugin"] --> agent["scripts/build-agent-plugin.mjs"]
  surfaces --> hermes["/compat/hermes/find-people.pack.yaml<br/>Hermes pack"]
  surfaces --> market["/.agents/plugins/marketplace.json<br/>Codex marketplace"]
  codex --> pack["/codex-pack/job-search-stack<br/>aggregate package"]
  agent --> mirror["/agent-plugin/<br/>byte-for-byte mirror"]
  surfaces -. "--check" .-> parity["surface parity tests"]
  agent -. "--check" .-> parity
  pack -. "--check" .-> parity
```

`/scripts/build-install-surfaces.mjs --check` writes nothing and fails when the Hermes pack or Codex marketplace drifts from the pins. `--refresh` resolves each product's default-branch head, advances the trio together, and rewrites surfaces. Re-verify before committing. The generated Hermes pack contains three pinned entries only: each plugin retains its own consent flow and remains separately removable.

`/scripts/build-agent-plugin.mjs` mirrors `/package.json`, `/plugin.json`, `/mcp.json`, `/bin/`, `/src/`, and `/skills/` byte for byte into `/agent-plugin/`. This package exists because hosts that scan their install tree, including Hermes' install-time guard, must not scan the repository root with reviewer-owned `/BENCHMARK.md`, `/docs/`, `/evaluation/`, and `/tests/`. The install identifier is `OWNER/jobsss/agent-plugin`. `/tests/agent-plugin-parity.test.mjs` rejects missing, extra, or changed bytes.

`/scripts/build-codex-pack.mjs` creates `/codex-pack/job-search-stack/`. It mirrors the exact pinned runtime and skill bytes because Codex on Windows cannot execute extensionless shebang launchers directly. `/.agents/plugins/marketplace.json` is the local marketplace root. The pack uses thin Node launch shims for extensionless JavaScript and Python products, with no forked business logic; `/codex-pack/job-search-stack/provenance.json` hashes every generated file and records the pins.

## Integration points

`/src/compat-probe.js` renders only temporary pointer configuration and runs an isolated client probe:

```sh
./bin/jobsss compat-probe --client <pi|omp|codex|hermes|claude> --config-dir <temp> --plugin-root <plugin>
```

It prints JSON with `verified` or `unverified`. Temporary HOME, XDG, and client state stay below `--config-dir`; real profiles are not read or written. The Claude wrapper at `/compat/claude/.claude-plugin/plugin.json` and `/compat/claude/mcp.json.template`, plus the Codex and Hermes templates at `/compat/codex/config.toml.template` and `/compat/hermes/config.yaml.template`, point at the canonical skill and launcher. They contain no policy, tools, or business logic.

`OWNER` is a publishing-owner placeholder in hosted examples and pin records. Replace it with the publishing organization or account before publishing.

## Entry points for modification

Advance the reviewed family only through `/scripts/build-install-surfaces.mjs --refresh`, then inspect the exact commit changes and re-run verification before committing. Regenerate generated surfaces and packages after canonical runtime or skill changes; do not hand-edit `/agent-plugin/`, `/codex-pack/`, `/.agents/`, or the Hermes pack.

## Key source files

| Path | Purpose |
| --- | --- |
| `/compat/README.md` | Compatibility policy, probe contract, and adapter limits. |
| `/compat/matrix.json` | Per-client truth labels and availability observations. |
| `/compat/install-pins.json` | Single source for the reviewed trio's commits. |
| `/scripts/build-install-surfaces.mjs` | Pin validation, generation, drift checking, and deliberate refresh. |
| `/scripts/build-agent-plugin.mjs` | Canonical byte mirror for installation hosts. |
| `/scripts/build-codex-pack.mjs` | Deterministic Codex aggregate adapter and provenance inventory. |
| `/src/compat-probe.js` | Isolated configuration rendering and client launch checks. |

## Related pages

- [Getting started](overview--getting-started)
- [MCP server](systems--mcp-server)
- [Tooling](how-to-contribute--tooling)
- [Development workflow](how-to-contribute--development-workflow)
- [Security](security)
- [Design decisions](background--design-decisions)
- [Configuration](reference--configuration)
- [MCP tool reference](api--tool-reference)
