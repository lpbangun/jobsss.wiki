# How to contribute
Active contributors: Logani Bangun

## Purpose

This section is for people changing JobSSS itself. The product is a standalone, zero-dependency ESM Agent Plugin: `bin/jobsss` launches `src/cli.js`, the stdio MCP server lives in `src/mcp.js`, and every piece of durable state lives under the host-provided `PLUGIN_DATA` directory. The repository is solo-maintained and pre-release (`0.1.0`), so the contribution loop is deliberately small: make a narrow change, run the focused acceptance command, regenerate any generated surface you touched, and report exactly what you ran.

Repository-wide instructions live in `AGENTS.md` and are the authority for commands and invariants. The pages here add the working detail behind them.

| Page | Read it when you need to |
| --- | --- |
| [Development workflow](how-to-contribute--development-workflow) | Branch, edit, regenerate, and check a change without disturbing user work. |
| [Testing](how-to-contribute--testing) | Run the acceptance bar, select narrow tests, and interpret environmental failures. |
| [Debugging](how-to-contribute--debugging) | Triage a launcher, MCP, state, renderer, release, or probe failure. |
| [Tooling](how-to-contribute--tooling) | Know which runtime and build-only tools a task needs. |
| [Patterns and conventions](how-to-contribute--patterns-and-conventions) | Match the code shape the tests already assume. |

## Picking up work

Start from evidence, not from a feature wishlist. The repository keeps a short, honest backlog:

- `DEFECT_LEDGER.md` lists open defects with severity. Rows marked `OPEN / HARNESS` or `OPEN / PLATFORM` are known environment limits, not product bugs to "fix" by editing tests.
- `CRITIQUE_3.md`, `CRITIQUE_4.md`, and `E2E_REPORT.md` record reviewer evidence and residual risks. Their "residual risks" sections name real work.
- `BENCHMARK.md` (and `docs/BENCHMARK-*.md`) is the frozen pass bar. Gates B1–B70 describe required behavior; read it to understand what a change must not break, never to edit it.
- `compat/matrix.json` records each client integration's reviewed `status` (`verified`, `built`, `intended`, or `unverified`) with supporting notes and the probe command to reproduce it.
- `droid-wiki/` is the documentation surface. Closing a documentation gap is a valid, low-risk first contribution.

Reproduce a problem against the real runtime before changing anything. `node bin/jobsss doctor --data <absolute dir>` and a direct `./bin/jobsss mcp --data <absolute dir>` session are usually enough; see [Debugging](how-to-contribute--debugging).

## Scope boundaries

The fastest way to break this repository is to edit an artifact that is owned by someone or something else. Three classes matter.

| Class | Paths | Rule |
| --- | --- | --- |
| Freely editable | `src/`, `bin/`, `skills/jobsss/`, `scripts/`, `compat/install-pins.json`, `README.md`, `INSTALL.md`, `TECHNICAL.md`, `AGENTS.md`, `droid-wiki/` | Change these directly. Keep changes small and inside one concern. |
| Generated, regenerate instead of editing | `agent-plugin/`, `codex-pack/job-search-stack/`, `.agents/plugins/marketplace.json`, `compat/hermes/find-people.pack.yaml` | Never hand-edit. Run the owning `scripts/build-*.mjs` and commit the result; see [Development workflow](how-to-contribute--development-workflow). |
| Frozen reviewer-owned, never edit | `BENCHMARK.md`, `docs/BENCHMARK-*.md`, `tests/jobsss-*.test.mjs`, `evaluation/` | These are the pass bar and the evaluation inputs. A failure here is a product defect signal. See [Testing](how-to-contribute--testing). |

Also invariant, regardless of which class you touch:

- No npm dependencies. `package.json` declares only `"type": "module"` and `engines.node >= 22`; adding a dependency changes the product's deployment story and is out of scope for a normal change.
- No new writable roots. Durable state goes through `src/store.js` under `PLUGIN_DATA`; never write into the plugin directory, and never invent a second data location.
- No claims of human-only outcomes. Do not add send, submit, approve, attest, schedule, or applied behavior anywhere in code, tool descriptions, or docs. The boundary is described in [Authority](systems--authority).
- No user, workspace, or credential values in committed bytes. Release and evidence outputs are path-free and timestamp-free by design.

## Definition of done

A change is done when all of these hold. None of them requires a git commit; committing and pushing are human decisions.

1. The focused acceptance command from `AGENTS.md` passes from the repository root when the change touches runtime behavior; see [Testing](how-to-contribute--testing) for the exact command and for narrower runs while iterating.
2. Every generated surface that mirrors changed bytes is regenerated, and its `--check` mode is clean afterwards. If you edited `bin/`, `src/`, `skills/jobsss/`, or a manifest, that means running the owning `scripts/build-*.mjs` and then its `--check` form.
3. If you changed runtime bytes (`bin/`, `src/`) or the `plugin.json` version, `evidence/native-validation.json` is regenerated with the pinned `evidence` command, and the SHA-256 cited in `RELEASE_REPORT.md` and `PRODUCTIZATION_REVIEW.md` is updated. A stale artifact must keep failing gate B67; never delete or weaken the check.
4. No frozen file changed. Verify with `git status` before reporting.
5. The report names the exact commands run and their outcome, plus any check you could not run and why (see the environmental failures in [Testing](how-to-contribute--testing)).

## Key source files

| Path | Why it matters to a contributor |
| --- | --- |
| `AGENTS.md` | Repository instructions: paths, commands, invariants, and the focused acceptance command. |
| `README.md` | User-facing behavior; the "Contributing" row points back to `AGENTS.md`. |
| `.github/workflows/ci.yml` | The two CI jobs, their pinned tool versions, and the exact commands they run. |
| `scripts/build-agent-plugin.mjs`, `scripts/build-install-surfaces.mjs`, `scripts/build-codex-pack.mjs` | Generated-surface owners; parity is enforced by CI and by `tests/agent-plugin-parity.test.mjs`, `tests/install-surfaces.test.mjs`, and `tests/portable-package.test.mjs`. |
| `src/cli.js`, `src/mcp.js` | Command dispatch and the MCP transport every runtime change ultimately flows through. |
| `src/store.js` | The single choke point for durable writes, locks, revisions, and redaction. |
| `src/packaging.js`, `src/packaging.lock.json` | Native target definitions and the only accepted pinned inputs. |
| `DEFECT_LEDGER.md`, `CRITIQUE_3.md`, `CRITIQUE_4.md`, `E2E_REPORT.md` | The honest backlog and reviewer evidence. |

Related pages: [Architecture](overview--architecture), [Systems](systems), [MCP server](systems--mcp-server), [Packaging and release](systems--packaging-and-release), [By the numbers](by-the-numbers).
