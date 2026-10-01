# Testing
Active contributors: Logani Bangun

## Purpose

JobSSS has no npm test script and no test framework beyond the Node test runner. Tests are plain ESM programs run with `node --test`, and the important ones are reviewer-owned: they are the pass bar, not a scoreboard. This page gives the exact commands, explains what CI runs, and explains which failures are the environment rather than the product.

## The focused acceptance command

This is the reviewer-owned bar quoted verbatim in `AGENTS.md`. Run it from the repository root:

```bash
node --test --test-concurrency=1 \
  tests/jobsss-gate0.test.mjs \
  tests/jobsss-mcp-compat.test.mjs \
  tests/jobsss-journey.test.mjs \
  tests/jobsss-persistence.test.mjs \
  tests/jobsss-discovery.test.mjs \
  tests/jobsss-workflows.test.mjs \
  tests/jobsss-integrity.test.mjs \
  tests/jobsss-release.test.mjs \
  tests/jobsss-adapters.test.mjs \
  tests/jobsss-authority.test.mjs \
  tests/jobsss-cross-platform.test.mjs
```

`--test-concurrency=1` is not optional. Several of these files drive a real stdio MCP subprocess against a temporary `PLUGIN_DATA`; running them in parallel makes the failures nondeterministic. Gate files are self-contained: `tests/jobsss-gate0.test.mjs` covers the early gates, and the rest are grouped by concern.

Run this before yielding any change that touches runtime behavior, and report the exact command you ran.

## What CI runs

CI is defined in `.github/workflows/ci.yml` and triggers on pushes to `main` and on every pull request, with `permissions: contents: read`. It is two jobs, not one matrix, and they intentionally differ.

| | `linux-acceptance` | `windows-packaging-smoke` |
| --- | --- | --- |
| Runner | `ubuntu-latest`, 45-minute timeout | `windows-latest`, 15-minute timeout |
| Node | `22.22.3`, pinned | `22.22.3`, pinned |
| Python | `3.12`, pinned | not installed |
| Surface checks | `--check` on all three build scripts | `--check` on all three build scripts |
| Acceptance bar | 10 gate files (the list above without `tests/jobsss-adapters.test.mjs`) | none |
| Adapters | `node --test --test-name-pattern="B33|B35|B41" tests/jobsss-adapters.test.mjs` | none |
| Packaging regressions | `tests/install-surfaces.test.mjs tests/resume-native-layout.test.mjs tests/sea-build-windows.test.mjs tests/portable-package.test.mjs` | same four files |

Two differences are deliberate and worth knowing before you wonder why CI and your laptop disagree:

- The Linux acceptance step runs 10 files; the `AGENTS.md` command also runs `tests/jobsss-adapters.test.mjs`. CI splits that file out so it can restrict it to the three gates (`B33`, `B35`, `B41`) that do not require installed client binaries.
- The Windows job deliberately runs only the Windows-safe packaging regressions. The frozen suite spawns the extensionless `bin/jobsss` launcher directly, which Windows cannot execute; that limitation is recorded in `DEFECT_LEDGER.md` as `D-10` and `D-12` and is a harness limit, not a product defect.

## Selecting narrow tests while iterating

Running the whole bar on every edit is slow. Two narrower forms cover most iteration, and both are still the same frozen assertions:

```bash
node --test --test-concurrency=1 tests/jobsss-integrity.test.mjs
node --test --test-concurrency=1 --test-name-pattern="B67|B70" tests/jobsss-native-evidence.test.mjs
```

`--test-name-pattern` matches test titles, which in this repository start with a gate identifier such as `B28`, `B33`, or `B67`. The adapter and native-evidence files in particular benefit from it: `tests/jobsss-native-evidence.test.mjs` contains `B67`, which downloads pinned inputs and is slow by design.

Always finish with the full focused command. A narrow run tells you that you fixed the thing you were looking at; it does not tell you that nothing else moved.

## Environmental failures versus real failures

A red test is not automatically a product defect. These are the causes that are environmental, and what they look like.

| Cause | Symptom | Why it is environmental |
| --- | --- | --- |
| Pinned Node `22.22.3` | A release or evidence run refuses with `checksum/sha256 mismatch ... refusing to build from an unpinned base`, or a cross-build refuses without `--node-binary`. | `src/packaging.lock.json` pins Node `22.22.3` and the exact `executableSha256` per target; only that executable is accepted for injection. CI installs exactly `22.22.3`. Building `current-host` on a different Node requires passing `--node-binary` with the locked executable, and the result is labeled `unverified`, never `verified`. |
| Missing `python3` | Native evidence or validator steps fail with a spawn error for `python3`. | Independent native-format validation (`pefile`, `macholib`, `altgraph`, driven by `scripts/native-validator.py`) is build/test-only. `python3` is needed at acceptance time only, never at runtime, and it is not an npm dependency. CI installs Python 3.12 for this reason; set `JOBSSS_PYTHON` to point at a compatible interpreter. |
| Missing client binaries | `B34` in `tests/jobsss-adapters.test.mjs` reports `client binary <name> was not found on PATH or in common install locations; the launch is unverified`, or a `compat-probe` run prints `status: "unverified"`. | The adapter and probe checks launch real host clients in isolated temporary configuration. With no client installed there is nothing to prove, and the honest answer is `unverified`, not `verified`. CI sidesteps the dependency by running only `B33|B35|B41`. |
| No network access | `B67` fails while downloading pinned official Node archives, postject, or validator wheels. | The evidence command downloads only checksum-pinned inputs into `JOBSSS_NATIVE_CACHE`; offline runs cannot acquire them. The cache directory must be absolute and outside the repository. |
| Platform limits | Executable-bit parity assertions fail and the frozen suite cannot spawn `bin/jobsss` on Windows. | `DEFECT_LEDGER.md` `D-10` and `D-12`: an NTFS checkout cannot represent POSIX executable bits, and Windows cannot execute an extensionless shebang launcher. The production Codex pack uses a Node launcher instead. |

If a failure is none of these, treat it as real. Report the failing gate identifier, the command, and the observed output rather than retrying until it goes away.

## Never weaken a frozen test

`BENCHMARK.md`, `docs/BENCHMARK-*.md`, `tests/jobsss-*.test.mjs`, and `evaluation/` are reviewer-owned. Do not:

- edit an assertion to match observed behavior;
- delete or skip a test, or add a `skip`/`todo` to make a run green;
- delete or weaken `evidence/native-validation.json` or the B67 check that detects a stale artifact;
- rename or repurpose the honesty properties the integrity gates assert.

The reviewer history in `CRITIQUE_3.md` and `CRITIQUE_4.md` shows the intended direction: when a frozen gate fails, the product is changed or a genuine test defect is raised explicitly, never silently relaxed. A frozen failure is a signal that a claim no longer holds — see [Patterns and conventions](how-to-contribute--patterns-and-conventions) for the vocabulary those gates pin.

## Key source files

| Path | Role |
| --- | --- |
| `AGENTS.md` | Source of the exact focused acceptance command. |
| `.github/workflows/ci.yml` | The two jobs, their pinned tool versions, and the exact command lists. |
| `tests/jobsss-gate0.test.mjs` | Early gates, and the file most likely to fail first on a structural break. |
| `tests/jobsss-mcp-compat.test.mjs`, `tests/jobsss-journey.test.mjs` | Transport compatibility and the end-to-end journey. |
| `tests/jobsss-integrity.test.mjs` | Grounding, projection safety, and anti-fabrication gates (for example `B28`). |
| `tests/jobsss-native-evidence.test.mjs` | Evidence currency and determinism gates `B65`–`B70`. |
| `tests/jobsss-adapters.test.mjs` | Client adapter truthfulness; `B34` needs installed clients. |
| `tests/helpers/` | Shared harnesses, including the live-MCP helper and the native-format validators. |
| `tests/install-surfaces.test.mjs`, `tests/portable-package.test.mjs`, `tests/resume-native-layout.test.mjs`, `tests/sea-build-windows.test.mjs` | The packaging regressions both CI jobs run. |
| `DEFECT_LEDGER.md` | Records known platform and harness limits that are not product bugs. |

Related pages: [Development workflow](how-to-contribute--development-workflow), [Debugging](how-to-contribute--debugging), [Tooling](how-to-contribute--tooling), [Patterns and conventions](how-to-contribute--patterns-and-conventions), [Packaging and release](systems--packaging-and-release), [By the numbers](by-the-numbers).
