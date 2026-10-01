# By the numbers

Data collected on 2026-09-30. Sizes come from the working tree of `fix/profile-import-recovery` (HEAD `a40a19b`); history numbers come from `git log` over all 109 commits. Counts exclude the packaged copies under `codex-pack/` and `agent-plugin/` unless stated, so nothing is counted twice.

## Size

The counted categories total 49,103 lines in 185 files. A few strays (`LICENSE`, `NOTICE`, dotfiles, the architecture diagram) sit outside these buckets; `src/packaging.lock.json` counts with JSON.

```mermaid
xychart-beta horizontal
    title "Lines by area (packaged copies excluded)"
    x-axis ["JS tests", "JS runtime", "Markdown docs", "JSON schemas and manifests", "Test fixtures", "Build scripts", "Python validator", "YAML"]
    y-axis "Lines" 0 --> 22000
    bar [21227, 14415, 6203, 4505, 1738, 545, 377, 93]
```

| Area | Files | Lines |
| --- | --- | --- |
| JavaScript tests and helpers (`tests/*.mjs`) | 69 | 21,227 |
| JavaScript runtime (`src/*.js`, `bin/jobsss`) | 27 | 14,415 |
| Markdown docs (root reports, `docs/`, `skills/`) | 25 | 6,203 |
| JSON schemas, manifests, lockfiles, evidence | 22 | 4,505 |
| Test fixtures (`tests/fixtures/`) | 36 | 1,738 |
| Build scripts (`scripts/*.mjs`) | 3 | 545 |
| Python validator (`scripts/native-validator.py`) | 1 | 377 |
| YAML (CI workflow, Hermes surface) | 2 | 93 |

Test code outweighs runtime code roughly 1.5 to 1 (21,227 vs 14,415 lines). The runtime is 26 modules in `src/` averaging 554 lines, fronted by a 5-line launcher (`bin/jobsss`). `tests/` holds 105 files: 55 `.test.mjs` files, 14 helper and quality-check `.mjs` modules, 23 JSON fixtures, and 13 Markdown fixtures (four of those are new on this branch, replacing four deleted ones). The config and manifest surface — JSON, YAML, and `.template` files outside tests, evidence, and the packaged copies — is 25 files. `package.json` declares zero dependencies and Node 22+; there is no `node_modules/`.

The MCP server exposes 61 tools — the `TOOLS` array in `src/mcp.js`, each paired with a handler — and the reviewer-owned bar in `BENCHMARK.md` carries 70 gates, numbered B1 through B70 with no gaps.

All 26 runtime modules exist three times in git: `src/`, `codex-pack/job-search-stack/products/jobsss/src/`, and `agent-plugin/src/`. That makes 78 tracked `.js` files in a 299-file repo, with the two packaged copies adding 28,820 lines; see [packaging and release](systems--packaging-and-release) for why.

## Activity

109 commits between 2026-08-24 and 2026-09-25, landing on 27 distinct days and tagged `v0.1.0` and `v0.1.1`:

| Week | Commits |
| --- | --- |
| 2026-W35 | 12 |
| 2026-W36 | 6 |
| 2026-W37 | 40 |
| 2026-W38 | 31 |
| 2026-W39 | 20 |

Week 2026-W37 (Sep 7–13) alone landed 40 commits — 37 percent of the history — including the busiest day, 2026-09-12, with 17. Weeks use ISO numbering (`%G-W%V`), consistent with [Lore](lore).

Churn concentrates where the design does. Touches count how often a file appeared in a commit's changed-file list:

| File | Touches |
| --- | --- |
| `src/domain.js` | 24 |
| `RELEASE_REPORT.md` | 24 |
| `PRODUCTIZATION_REVIEW.md` | 24 |
| `src/mcp.js` | 21 |
| `evidence/native-validation.json` | 20 |
| `README.md` | 20 |
| `src/workflows.js` | 17 |
| `src/discovery.js` | 17 |
| `skills/jobsss/SKILL.md` | 16 |
| `src/relationships.js` | 14 |

The hotspots are the runtime core — `src/domain.js`, `src/mcp.js`, `src/workflows.js`, `src/discovery.js`, `src/relationships.js` — the modules that own durable state, tool dispatch, and pipelines (see [Architecture](overview--architecture)). The two review reports and the generated `evidence/native-validation.json` rank beside them because the rules regenerate native evidence whenever runtime bytes change. By directory: `src/` 180, `tests/` 135, `codex-pack/` 93, `agent-plugin/` 61, `skills/` 34, `compat/` 24.

## Bot-attributed commits

Exactly one commit body in 109 (0.9 percent) carries a `Co-authored-by: ...[bot]` trailer — `factory-droid[bot]` on "fix: anchor salary parsing, required-stack gates, and travel caps" — the only commit with any co-author trailer. Treat that as a strict lower bound on machine-assisted work, not a measurement: inline AI tools leave no trace in git metadata, and the rest of the history is single-author.

## Complexity

| Module | Lines |
| --- | --- |
| `src/discovery.js` | 1,575 |
| `src/domain.js` | 1,305 |
| `src/workflows.js` | 1,220 |
| `src/relationships.js` | 1,087 |
| `src/store.js` | 873 |
| `src/composition.js` | 770 |
| `src/resume-compiler.js` | 766 |
| `src/documents.js` | 654 |

The largest module is nearly three times the 554-line average. Across `src/`, 252 lines begin with `export` — 211 functions, 38 const or class declarations, and 3 re-export or default lines — just under 10 per module. The import graph is hub-shaped rather than deep: `src/store.js` is imported by 9 of the 26 modules and `src/version.js` by 5, while the entry points stay thin (`bin/jobsss` at 5 lines, `src/cli.js` at 113).

The longest file in the repo is `BENCHMARK.md` at 2,026 lines (118,126 bytes), ahead of `tests/helpers/resume-rebuild-checks.mjs` (1,842) and `src/discovery.js` (1,575). The generated `evidence/native-validation.json` alone is 2,142 lines, nearly half the JSON total.
