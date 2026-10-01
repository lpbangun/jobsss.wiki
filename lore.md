# Lore

JobSSS is one month of recorded work: 109 commits from 2026-08-24 to 2026-09-25, all by one maintainer (Logani Bangun), wrapped in reviewer and auditor rounds that left frozen documents at the repo root. Dates below come from git. The counting is in [by-the-numbers](by-the-numbers); the shape of the plugin is in [overview](overview).

## Eras

### The JobOS port (Aug 24–25)

The repo opened on Aug 24 with a six-line README (`c400dff`) and, hours later, a full plugin foundation (`985b186`): a frozen `BENCHMARK.md`, the skill, manifests, and gate0 tests. That first pass bar assumed JobOS on PATH. One day later, `58d78ee` ("Make JobSSS standalone") cut the cord: `bin/jobsss` and the first four `src/` modules shipped, and the standalone lock superseded the Aug 24 foundation bar while preserving B1–B4. The split appears to have been the plan all along. NOTICE keeps the debt honest — the runtime ports proven behavior from the MIT-licensed JobOS project, which stays read-only and is never imported or spawned.

### Core journey build-out (Aug 26–28)

`f46ba1e` ported the standalone core workflows on Aug 26 with 43 MCP tools; `src/workflows.js` and `src/discovery.js` were born that day, along with real public job intake and ATS discovery (`6a325a7`). The month's themes show up early: grounding, proof-grounded answers, terminal workflow closure with state redaction, and exact interview evidence provenance (`c47c557`). `CRITIQUE_3.md` (Aug 28) records reviewer iteration 3 of a maximum 5 ending in PASS.

### Productization and native packaging (Sep 1–5)

`ba2123e` ("Productize standalone JobSSS plugin") opened September and grew the bar to B30–B41. `8b2db25` added cross-platform release definitions (B42–B47) on Sep 2, the day `PRODUCTIZATION_REVIEW.md` and `RELEASE_REPORT.md` first appeared. Sep 3 brought native SEA packaging (B48–B60); the native evidence gaps were corrected Sep 4–5 (`a380827`, `dd9497b`, B61–B70). `CRITIQUE_4.md` (Sep 4) records the independent native-evidence final review as PASS. Every round extended the bar without weakening earlier gates.

### Corrections, lane integration, and public docs (Sep 7–13)

Verified-integrity corrections led into the heaviest week: the Greenhouse promotion and P1b/P3 integration merges (Sep 9–10), then five lane merges on Sep 12 (RC-2 through RC-6), each reported full lane acceptance. On Sep 12 `61024e4` rewrote the README with an architecture diagram advertising 47 tools, true that day. The evidence-currency rule (runtime bytes change, so native evidence must be regenerated) was recorded in AGENTS.md Sep 12–13 (`e65594c`).

### The sourcing mission (Sep 15–16)

`93c9de3` added the ohshi.work sourcing adapter and `390dabb` the robots policy work, both Sep 15. The evaluator was frozen (`42ba3a5`) and then re-frozen three times by errata E1, E2, and E3 — all on Sep 15 — leaving four frozen evaluator versions as preserved evidence. The live v1.1 envelope fix and the frozen limit of 25 landed Sep 16 (`2c3f7ad`). Every outbound fetch obeys published site policy, and a denial means zero content requests. The story is in [sourcing mission](background--sourcing-mission).

### The grounded resume rebuild (Sep 16–19)

`3143a15` (Sep 16) added the dated resume model, three looks, and optional LaTeX print; `RESUME_PARITY.md` froze gold artifacts the same day. `c868bd3` (Sep 18) added the evidence-first IR compiler and deterministic LaTeX, and `RESUME_REBUILD.md` plus `JOURNEY_RESUME.md` froze as iteration-0 acceptance bars that day. Copy-fidelity fixes and the resume-parity merge followed (`4331dd7`). The full account is in [resume rebuild](background--resume-rebuild).

### Install surfaces and the verified pack (Sep 20–22)

Sep 20 brought bounded multi-job preparation batches (`9d5361a`), native contact-brief import with duplicate reconciliation (`880aac5`), and the thin agent-plugin install surface (`4dea98d`). Sep 21 delivered the one-action install surface for the reviewed trio (`082d0d5`), the verified Codex job-search pack (`6228d0c`), and pinned CI release runtime. `E2E_REPORT.md` and `DEFECT_LEDGER.md` (Sep 21) record four isolated profile journeys on Windows and 13 defects — 10 fixed, 3 open. `v0.1.0` was tagged Sep 22 on the e2e-hotfix merge (`bd2ad90`).

### Profile recovery and comparable designs (Sep 24–25)

Sep 24 declared the portable package runtime (`d6f3e9f`), recovered profile imports with safe archiving (`66341ef`), and added first-class grounded resume rendering (`04ac58d`) — local Chrome/Edge browser print via `src/resume-browser.js`, failing closed instead of silent fallback. `v0.1.1` was tagged Sep 24 on the release-readiness merge (`2a29c7a`). Sep 25 (`a40a19b`) added comparable resume designs: the same canonical content rendered in every design under one shared content hash, with no design declared a winner. The tool surface reached 61.

## Longest-standing features

`src/domain.js` and `src/mcp.js` (born Aug 25) have weathered the most change and stayed core: `domain.js` is the top-churned runtime file (~2,211 changed lines) and `mcp.js` grew the tool surface from 43 to 61. Its oldest surviving lines date to the Aug 26 port (`f46ba1e`). `src/workflows.js` and `src/discovery.js` (Aug 26) and `src/store.js` (Aug 25) survived every later rewrite, and `skills/jobsss/SKILL.md` plus `tests/jobsss-gate0.test.mjs` (Aug 24) have outlived a 105-file test tree.

## Deprecated features

- **The JobOS dependency itself.** The 2026-08-24 JobOS-on-PATH foundation bar (B1–B4) was superseded by the standalone lock on Aug 25. The runtime must not resolve, import, or spawn JobOS; it survives only as a read-only reference and NOTICE attribution.
- **Stale tool-count claims.** `docs/jobsss-architecture.mmd` still says 47 tools (true around Sep 9–12) and the README tool table says 57 (true at `v0.1.0`), while `src/mcp.js` registers 61 today. Each was honest when frozen.
- **Earlier resume paths.** Earlier per-material native rendering was replaced by the canonical compiler plus browser-print split, and a missing browser now fails closed instead of falling back.

## Major rewrites

- **Resume rendering** (Sep 16–25): dated resume model with LaTeX print, then the evidence-first IR compiler, then the browser-printed first-class path, then comparable designs. Three frozen bars govern it.
- **Persistence**: store schema v1 → v2, migrated losslessly in memory — all ids and fields keep, and a migration audit entry is added. Future schemas are rejected, never rewritten.
- **Packaging hardening**: the B48–B64 native remediation rounds, corrected in `PRODUCTIZATION_REVIEW.md`, plus the evidence-currency rule regenerating `evidence/native-validation.json` in two fresh processes with separate empty caches whenever runtime bytes change. See [design decisions](background--design-decisions).

## Growth trajectory

109 commits in 33 days: 12 in ISO week W35 (Aug 24–30), 6 in W36, 40 in W37 (Sep 7–13, the peak), 31 in W38, 20 in W39. Tests grew from 6 files on Aug 25 to 105 tracked files on Sep 25 (55 of them `*.test.mjs`). The MCP surface climbed 43 → 45 → 47 → 51 → 53 → 57 → 61 tools. Tags: `v0.1.0` on 2026-09-22, `v0.1.1` on 2026-09-24.
