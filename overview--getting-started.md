# Getting started

JobSSS needs Node.js 22 or newer and nothing else: no npm install, no API key, no account. A standalone release build drops even the Node requirement at runtime. The only other input is a writable data directory.

## Prerequisites

| Requirement | Notes |
| --- | --- |
| Node.js ≥ 22 | for the source launcher (`bin/jobsss` has a `#!/usr/bin/env node` shebang); the release binary needs none |
| `python3` | only for build/acceptance-time native-format validation, never at runtime |
| Local Chrome or Edge | only for resume PDF export; `doctor.resumeRenderer` reports detection, and a missing browser fails with `resume_renderer_unavailable` |
| A writable `PLUGIN_DATA` dir | the single durable state root |

## Run it

From a source checkout:

```bash
git clone https://github.com/OWNER/jobsss.git && cd jobsss
./bin/jobsss --help              # usage for every subcommand
./bin/jobsss doctor --data /path/to/data
./bin/jobsss start  --data /path/to/data
```

As an MCP server (the normal mode for an agent host):

```bash
./bin/jobsss mcp --data /path/to/data
```

`mcp.json` at the repository root declares exactly this command with `${PLUGIN_DATA}` expanded by the installing host. For install surfaces per client (Hermes pack, Codex marketplace, portable package), follow [INSTALL.md](https://github.com/OWNER/jobsss/blob/main/INSTALL.md); the rules that keep those surfaces honest are in [Compat and install surfaces](systems--compat-and-install-surfaces).

## Smoke-test the journey by hand

The core journey is nine tools, in order, all offline:

1. `doctor` — check the launcher and data directory.
2. `start` — initialize (or migrate) durable state.
3. `create_profile` — create a profile from a resume, extracting proof candidates.
4. `import_job` — take in a job posting (inline text or a staged file).
5. `list_jobs` — see the imported, deduplicated jobs.
6. `score_job` — deterministic seven-dimension fit.
7. `pursue_job` — record pursuit and readiness tasks.
8. `applications_plan` — read pipeline readiness and next actions.
9. `review_queue` — see what needs a human, then complete it on `./bin/jobsss decide --data <dir> --list`.

The skill routes the same journey as slash intents (`/jobsss doctor`, `/jobsss start`, …) in `skills/jobsss/SKILL.md`. Argument shapes are pinned in `skills/jobsss/references/standalone-journey.md`.

## Human decisions

Only the trusted local CLI completes authoritative actions, bound to an exact `id` + `revision` + `contentHash`:

```bash
./bin/jobsss decide --data /path/to/data --list
./bin/jobsss decide --data /path/to/data \
  --action proof.verify --id <id> --revision <n> --content-hash <sha256>
```

There are 13 such actions (proof verification, artifact review/approve/reject, contact approve/suppress, story verify/retire, debrief record/correct, outreach sent/outcome, observed application status). The full contract is in [Authority](systems--authority) and `skills/jobsss/references/human-only-handoffs.md`.

## Run the tests

The reviewer-owned acceptance bar from the repository root:

```bash
node --test --test-concurrency=1 tests/jobsss-gate0.test.mjs \
  tests/jobsss-mcp-compat.test.mjs tests/jobsss-journey.test.mjs \
  tests/jobsss-persistence.test.mjs tests/jobsss-discovery.test.mjs \
  tests/jobsss-workflows.test.mjs tests/jobsss-integrity.test.mjs \
  tests/jobsss-release.test.mjs tests/jobsss-adapters.test.mjs \
  tests/jobsss-authority.test.mjs tests/jobsss-cross-platform.test.mjs
```

A few gates (release and native evidence) additionally require the checksum-pinned official Node v22.22.3 executable and `python3`; on other hosts they fail closed with `refusing to build from an unpinned base` by design. How to read a red run is covered in [Testing](how-to-contribute--testing).

## Build a standalone release

```bash
./bin/jobsss release --out /abs/out --target current-host
```

This bundles the runtime into a single native executable with the pinned Node SEA injector, so no runtime needs to exist on `PATH`. Repeated clean builds are byte-identical; cross-built targets stay labeled `unverified` until exercised on a real matching host. Details and honesty rules in [Packaging and release](systems--packaging-and-release).

## Where to read next

- [Architecture](overview--architecture) — how the pieces connect.
- [MCP tool reference](api--tool-reference) — all 61 tools.
- [Configuration](reference--configuration) — environment variables and CLI flags.
- [Debugging](how-to-contribute--debugging) — when something fails.
