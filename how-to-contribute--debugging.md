# Debugging
Active contributors: Logani Bangun

## Purpose

JobSSS fails in a small number of places: the launcher and data directory, MCP framing and typed tool errors, stale state revisions, a missing resume renderer, the pinned-input boundary in the release and evidence commands, and isolated client probes. This page maps each symptom to the command that diagnoses it and the source file that produces it, so you can tell a real defect from an environment limit.

## First moves

Run these three before reading any source. They separate "the runtime cannot start" from "the runtime started and reported something":

```bash
node bin/jobsss --help
node bin/jobsss doctor --data <absolute dir>
./bin/jobsss mcp --data <absolute dir>
```

`--help` prints the full command surface and exits 0. `doctor` prints a JSON diagnosis without modifying state. The `mcp` invocation starts the server on stdio and emits nothing until you write a frame; if it exits immediately, its message names the missing input.

```mermaid
flowchart TD
  A["Command fails or a tool returns an error"] --> B{"does the process<br/>start at all?"}
  B -->|no| C["launcher / data directory<br/>src/cli.js, src/mcp.js"]
  B -->|yes, protocol error| D["MCP framing<br/>src/mcp.js"]
  B -->|yes, tool isError| E["typed domain error<br/>src/domain.js, src/store.js"]
  E --> F{"code contains<br/>revision or lock?"}
  F -->|yes| G["re-read state, then retry<br/>src/store.js"]
  F -->|no| H["read the code map in this page"]
```

## Triage table

| Symptom | Diagnose with | Produced by |
| --- | --- | --- |
| `jobsss mcp requires --data <dir> (or PLUGIN_DATA)` and exit code 2 | Pass `--data <absolute dir>`, or export `PLUGIN_DATA` | `runFromArgv` / `parseDataDir` in `src/mcp.js` |
| `requires --data <dir>` and exit code 2 for `doctor` or `start` | `node bin/jobsss doctor --data <dir>` | `runCli` in `src/cli.js` |
| `missing bundled runtime: <path>/src/mcp.js` and exit code 1 | Confirm the checkout is complete and you are running the source launcher | `runCli` in `src/cli.js` (source mode only; a bundle skips the check) |
| `unknown command: <cmd>` plus help, exit code 1 | `node bin/jobsss --help` for the valid subcommands | `runCli` in `src/cli.js` |
| `unsafe_data_dir` | Confirm `PLUGIN_DATA` is not inside the installed plugin directory | `ensureDataDir` in `src/store.js` |
| `Missing --data <dir> and PLUGIN_DATA` thrown at startup | Pass `--data` or `PLUGIN_DATA` to the MCP entry point | `startMcp` in `src/mcp.js` |
| MCP client sees a JSON-RPC error object | Check the code against the framing table below | `handleLine` in `src/mcp.js` |
| A tool result has `isError: true` | Parse the text as JSON and read `error.code` | `toolErrorResult` in `src/mcp.js` |
| `stale_revision` | Re-read the entity, then retry with the current integer `expectedRevision` | `commitStore` in `src/store.js` |
| `store_locked` | Wait for the other process to finish, then retry; verify no dead holder | `acquireLock` / `commitStore` in `src/store.js` |
| `expected_revision_required` | Pass `expectedRevision` for profile archive/restore | `archiveProfile` / `restoreProfile` in `src/domain.js` |
| `resume_renderer_unavailable` | `node bin/jobsss doctor --data <dir>` and read `resumeRenderer` | `src/resume-browser.js`, reported by `doctor` in `src/domain.js` |
| `release: checksum/sha256 mismatch ...` | Check `--node-binary` against `src/packaging.lock.json` | `releaseCommand` in `src/release.js` |
| `evidence: JOBSSS_NATIVE_CACHE ...` | Pass an absolute cache directory outside the repository | `evidenceCommand` in `src/evidence.js` |
| `compat-probe` prints `status: "unverified"` | Read the `reason` field; install the client or point `--plugin-root` at the plugin | `runCompatProbe` in `src/compat-probe.js` |

## Launcher and data directory

`bin/jobsss` is a three-line shim that hands `process.argv` to `runCli` in `src/cli.js`. Everything else routes from there, including the standalone release binary built by `src/sea-build.js`, so a bug reproduced through the source launcher also affects releases.

- `runCli` prints help for no arguments or `--help`/`-h`, prints the version for `--version`/`-V`, and rejects an unknown command with exit code 1.
- In source mode only, `runCli` verifies that `src/mcp.js` exists and exits 1 with `missing bundled runtime: <path>` if it does not. A standalone SEA bundle embeds the runtime and skips this check.
- `doctor` and `start` accept `--data <dir>` or fall back to `PLUGIN_DATA`; with neither they print `requires --data <dir>` and exit 2.
- `doctor` never writes. It reports `ok`, `status`, `writable`, `storeExists`, `dataDir`, and `launcher`, plus `resumeRenderer` on a healthy installation. A corrupt `store.json` returns `status: "corrupt_store"`; a store from a newer schema returns `status: "unsupported_schema"`. Both are diagnoses, not repairs.
- `ensureDataDir` in `src/store.js` refuses a data directory inside the installed plugin directory with `unsafe_data_dir`. This is the state-isolation invariant, not a bug.

## MCP framing and typed tool errors

`src/mcp.js` accepts two frame shapes on one stream: a `Content-Length:` header frame and newline-delimited JSON (JSONL). Limits are `maxRequestBytes` (1 MiB) and `maxHeaderBytes` (8 KiB); overflow produces `MCP header exceeds limit`, `Missing Content-Length`, `MCP request exceeds limit`, or `Incomplete MCP request`, each answered as a parse error and then closed.

Protocol errors are JSON-RPC codes on the envelope:

| Code | Meaning | Site |
| --- | --- | --- |
| `-32700` | The frame body is not parseable JSON, or the frame is truncated | `parseError` / `handleLine` |
| `-32600` | The envelope is invalid: wrong `jsonrpc`, non-string `method`, invalid `id`, or non-object/non-array `params` | `handleLine` |
| `-32601` | Unknown method | `handleLine` |
| `-32602` | Invalid params, an unknown or blocked tool, or a schema violation | `validateToolInput`, `callTool`, outer catch in `handleLine` |

Two error classes travel through the tool path, and mixing them up wastes time:

- **Protocol failures** stay protocol errors. `callTool` throws `mcp_tool_not_available` for a name that is not an advertised own property of the handler map, and `invalid_params` for a schema violation. Both are rethrown as `-32602`. The input schema is enforced centrally, before any domain code runs, so an invalid argument never mutates state.
- **Business failures** are returned as a normal tool result with `isError: true`. `toolErrorResult` encodes the payload as a JSON string so both modern `isError` readers and legacy readers that parse the text see the failure: `{"ok":false,"error":{"code":"<code>","message":"<message>"}}`. The code is the typed code from the domain layer, for example `unknown_profile`, `unsafe_intake_path`, or `stale_revision`. A blocked human-only status is normalized to the fixed message `external_status_forbidden: blocked human-only status is not available to MCP`.

Notifications — a valid envelope with no `id` — are silent and never dispatch. `tools/list` always advertises the full registry; `tools/call` is the only method that mutates.

## Stale revisions and locks

Every durable write goes through `commitStore` in `src/store.js`, which takes an exclusive `jobsss.lock`, checks the caller's `expectedRevision` when one is supplied, runs the mutation, writes `store.json` atomically, and regenerates the projections.

- `Stale write rejected: expectedRevision <n> does not match current revision <m>` with code `stale_revision` means someone else committed in between. The correct fix is to re-read the entity, take the new integer revision, and retry — never to force the write.
- `PLUGIN_DATA is locked by another live process (pid <n>)` with code `store_locked` means a second writer is active. Stale locks from dead processes are removed and retried automatically; a live holder is not.
- Mutations return the new revision, which is what the next call should pass. `archive_profile` and `restore_profile` require it explicitly (`expected_revision_required`).
- A readable-but-unparseable or wrongly-shaped `store.json` fails with `invalid_store`, and a future schema fails with `unsupported_schema_version`. Neither is repaired in place.

## Resume renderer missing

Resume PDF export is bound to a real local Chrome or Edge executable; the native renderer is never silently substituted for a resume PDF.

- `detectResumeRenderer` and `renderResumeBrowser` in `src/resume-browser.js` probe known Chrome/Edge locations and honor `JOBSSS_RESUME_BROWSER`. With no executable found, the capability reports `available: false` and instructions to install a browser or set the variable.
- Rendering with the capability unavailable throws code `resume_renderer_unavailable`.
- `doctor.resumeRenderer` (from `doctor` in `src/domain.js`) is the supported way to check the capability, and it is what to check first when PDF output is missing. In WSL, the executable must be reachable from the WSL runtime.

## Release and evidence pinned-input refusal

Both commands fail closed rather than build from something unverified.

`releaseCommand` in `src/release.js` will refuse, in this order:

- `release: invalid --node-binary: cannot read <path>` when the supplied path is unreadable.
- `release: mismatched --node-binary` or `release: wrong architecture for --node-binary` when the executable's format or architecture does not match the target.
- `release: checksum/sha256 mismatch for --node-binary` when the bytes are not the locked official Node executable for that target.
- `release: checksum/sha256 mismatch ... refusing to build from an unpinned base` when the Node running the build is not the locked executable for a `current-host` build.
- `release refuses to copy symlink ...` with code `unsafe_release_path` when the output tree would carry a symlink.
- `unsupported target <id>; expected one of ...` for an unknown target.

The message names the target and the locked version, so compare it against `src/packaging.lock.json` (`nodeVersion`, `officialNode[].executableSha256`) before changing anything. Non-host targets require `--node-binary` and are labeled `unverified`; structural validation is never platform runtime verification.

`evidenceCommand` in `src/evidence.js` refuses before downloading anything:

- `evidence: JOBSSS_NATIVE_CACHE must be a caller-selected absolute external directory` for an unset or relative cache path.
- `evidence: JOBSSS_NATIVE_CACHE must be outside the repository` for a path inside the plugin tree.
- `evidence: checksum/sha256 mismatch: got <hash>, expected <hash>` for a corrupted download, a planted cache entry, or a mismatched pin.
- `evidence: <command> exited <n>` or `evidence: <command> failed to run` when `curl`, `tar`, `unzip`, or `python3` is unavailable.

Regenerating evidence is required whenever `bin/`, `src/`, or the `plugin.json` version changes; see [Development workflow](how-to-contribute--development-workflow).

## Compat probes

```bash
./bin/jobsss compat-probe --client <pi|omp|codex|hermes|claude> --config-dir <temp dir> --plugin-root .
```

`runCompatProbe` in `src/compat-probe.js` accepts only the clients in its frozen `COMPAT_CLIENTS` list, requires `--config-dir`, and confines all configuration to that temporary directory: `HOME`, `XDG`, and per-client home overrides. Real client profiles are never read or written.

- Usage errors (unknown option, missing or invalid `--client`, missing `--config-dir`) print a diagnostic and exit 2.
- A successful probe always exits 0 and prints a JSON payload whose `status` is `verified` or `unverified`. `unverified` is a normal, honest outcome with an exact `reason`, for example when the client binary is absent or `--plugin-root` lacks `bin/jobsss`.
- `verified` is claimed only after a real isolated launch in temporary configuration. Treat a locally `unverified` probe as an environment gap, not a product failure; the reviewed status per client is in `compat/matrix.json`.

## Key source files

| Path | Role |
| --- | --- |
| `bin/jobsss` | Launcher shim; resolves the bundled runtime independent of the working directory. |
| `src/cli.js` | `runCli` dispatch, help text, and exit codes 1 and 2. |
| `src/mcp.js` | `startMcp`, `handleLine`, `callTool`, `validateToolInput`, `toolErrorResult`, framing limits and JSON-RPC codes. |
| `src/store.js` | `ensureDataDir`, `acquireLock`, `commitStore`, `stale_revision`, `store_locked`, `invalid_store`, `unsupported_schema_version`. |
| `src/domain.js` | `doctor`, `mutate`, and the typed domain-usage errors (`unknown_profile`, `expected_revision_required`, `unsafe_intake_path`). |
| `src/resume-browser.js` | Renderer detection and the `resume_renderer_unavailable` failure. |
| `src/release.js` | Target resolution, `--node-binary` enforcement, unpinned-base refusal. |
| `src/evidence.js` | `evidenceCommand`, lock validation, pinned-download checksums, external-cache enforcement. |
| `src/compat-probe.js` | `COMPAT_CLIENTS`, isolated probe execution, `verified`/`unverified` payloads. |
| `src/packaging.lock.json` | The pinned Node version, postject, official inputs, and validator hashes. |
| `compat/matrix.json` | Reviewed per-client integration status. |

Related pages: [Development workflow](how-to-contribute--development-workflow), [Testing](how-to-contribute--testing), [Tooling](how-to-contribute--tooling), [MCP server](systems--mcp-server), [Persistence](systems--persistence), [Rendering and documents](systems--rendering-and-documents), [Authority](systems--authority).
