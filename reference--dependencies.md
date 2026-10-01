# Dependencies
Active contributors: Logani Bangun

## Purpose

JobSSS has zero npm dependencies at runtime: `package.json` declares no `dependencies` and no `devDependencies`, and the runtime is pure ECMAScript modules over the Node standard library. Everything the plugin can use beyond that is either a host-provided directory, an optional local executable probed at runtime, or a build/test-only input that is checksum-pinned in `src/packaging.lock.json` and never shipped. This page is the complete dependency story, including what is deliberately *not* a dependency.

## Runtime dependency surface

| Dependency | Status | Defined by |
| --- | --- | --- |
| npm packages | None — zero `dependencies`/`devDependencies` | `package.json` |
| Node standard library | `node:fs`, `node:path`, `node:crypto`, `node:url`, `node:os`, `node:child_process`, `node:zlib` — the only imports in `src/` | `src/*.js` |
| JobOS | Not a dependency. MIT-licensed concept source for attributed ports (persistence, scoring, MCP framing); never imported, resolved, or spawned at runtime | `src/store.js`, `src/mcp.js` headers; root `LICENSE` |
| API keys / credentials | None — the runtime needs no keys and its core journey is offline | `plugin.json` description; `AGENTS.md` |

## Runtime requirements by mode

- **Source runtime** (`bin/jobsss` from a checkout) requires Node >= 22 on `PATH` (`package.json` `engines`; the launcher is `#!/usr/bin/env node` importing `src/cli.js`). No installation step, no `npm install`, no lockfile at runtime.
- **Standalone release** (`./bin/jobsss release`) is a Node single-executable-application build: the runtime is embedded in one binary, so the released runtime needs nothing on `PATH`. A release built from cross-built official inputs or on an unavailable host is labeled `unverified`, never `verified`.
- **Both modes** require a writable `PLUGIN_DATA` directory outside the plugin tree (see [Configuration](reference--configuration)).

## Optional local adapter: Chrome/Edge for resume PDFs

Resume PDF export is the one runtime capability that needs an external executable, and it is deliberately narrow (`src/resume-browser.js`):

- `detectResumeRenderer()` probes standard Chrome and Edge install locations per platform, or the explicit `JOBSSS_RESUME_BROWSER` path, and `doctor.resumeRenderer` reports the result.
- The adapter only prints plugin-generated resume HTML from a local file: it launches the browser headless with networking disabled (`--host-resolver-rules=MAP * ~NOTFOUND`, `--disable-background-networking`) and never navigates to any employer site. It also runs a layout QA pass and enforces a one-page, searchable-text Letter PDF before accepting the output.
- A missing browser fails with `resume_renderer_unavailable` — there is no silent fallback: the native PDF renderer in `src/documents.js` still covers other materials (for example cover letters, with the optional tectonic path in `src/resume-latex.js` skipped via `JOBSSS_PDF_ENGINE=native` when undesired), but it can never silently substitute for a resume PDF.

## Build/test-only pinned inputs

Everything in `src/packaging.lock.json` is marked `buildOnly: true` and is downloaded into a temporary cache (`JOBSSS_NATIVE_CACHE`, defaulting to `os.tmpdir()/jobsss-native-gate-cache` in `src/packaging.js`), never committed and never present at runtime.

| Input | Pin | Constraints |
| --- | --- | --- |
| Official Node executables | version 22.22.3, one pin per target (`linux-x64`, `linux-arm64`, `darwin-x64`, `darwin-arm64`, `win-x64`), each with archive and executable SHA-256 | `jobsss release --node-binary` accepts only the executable whose exact `executableSha256` is recorded for that target; verification happens before any blob generation or injection, and a mismatched file writes no launcher. |
| postject | 1.0.0-alpha.6 with pinned tarball SHA-256 | The Node SEA injector used to embed the runtime blob; cache entries are checksum-verified before use. |
| pefile / macholib / altgraph | 2024.8.26 / 1.16.3 / 0.17.4, each with pinned wheel SHA-256 | Independent native-format validators for PE and Mach-O evidence; run through `python3` (or `JOBSSS_PYTHON`) only at build/acceptance time by `src/evidence.js` and the test helpers — never at runtime. |

Two packaging consequences worth stating: the signed official `node.exe` is staged unsigned for injection (its certificate-table directory is zeroed in a private copy and the pinned postject drops the certificate bytes), so a Windows release must be re-signed on a matching Windows host; and the canonical native evidence (`evidence/native-validation.json`) is only current for the exact runtime bytes it was generated against, per the evidence-currency invariant in `AGENTS.md`.

## Companion plugins are not dependencies

`compat/install-pins.json` pins a reviewed trio of separate Agent Plugins — `jobsss`, `people-finder`, and `contact-brief` — each at an exact 40-character commit. The two companions are optional, independently installed products, not libraries or services JobSSS loads:

- JobSSS runs its entire journey without either of them; no code path imports, spawns, or calls them.
- Their output reaches JobSSS only as host-supplied input: `contact-brief.v1` JSON or contact cards through `import_contact`, and attributed contact evidence or structured misses through `record_contact_discovery` (`src/relationships.js`, `src/composition.js`). A provider-reported address is recorded with its attribution and is never treated as a verified mailbox.
- The generated install surfaces under `compat/` carry metadata only (no product bytes), grant no consent, and are never a runtime dependency; the pins advance deliberately as a trio via `scripts/build-install-surfaces.mjs --refresh`.

## Key source files

| Path | Why it matters |
| --- | --- |
| `package.json` | Zero dependencies, `engines.node >=22`, ESM (`type: module`), shipped files list. |
| `src/packaging.lock.json` | Pins postject, the five official Node executables, and the three python validators. |
| `src/packaging.js` | Target definitions, cache directory, pinned download and checksum verification. |
| `src/release.js` | Release CLI and the `--node-binary` checksum enforcement. |
| `src/resume-browser.js` | The Chrome/Edge resume print adapter and its network-blocked launch flags. |
| `src/documents.js`, `src/resume-latex.js` | Native and optional tectonic PDF paths for non-resume materials. |
| `src/evidence.js` | Build-time validator invocation (`python3` / `JOBSSS_PYTHON`) and cache handling. |
| `compat/install-pins.json` | The pinned companion-plugin trio and their exact commits. |

## Related pages

- [Configuration](reference--configuration)
- [Data models](reference--data-models)
- [Packaging and release](systems--packaging-and-release)
- [Client compatibility and install surfaces](systems--compat-and-install-surfaces)
- [Rendering and documents](systems--rendering-and-documents)
- [By the numbers](by-the-numbers)
