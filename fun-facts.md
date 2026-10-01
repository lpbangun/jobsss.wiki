# Fun facts

Small verified oddities from the JobSSS repository. The full story with dates is in [lore](lore); the release machinery behind several of these is in [packaging and release](systems--packaging-and-release).

## The name is three S's on purpose

JobSSS reads as a triple-S job-search skill. The plugin ships exactly one skill, `jobsss`, served by exactly one bundled MCP server (`bin/jobsss mcp --data ${PLUGIN_DATA}`). It descends from JobOS — NOTICE maps six modules of attributed ports — yet the runtime never imports, requires, or spawns JobOS, which stays a read-only reference. No commit explains the name; it appears to be "JobOS" with the OS swapped for search-flavored S's.

## Zero dependencies, audited to the byte

`package.json` is 62 bytes and holds no dependencies at all — just `"type": "module"` and a `node >= 22` engines field. The only pinned things anywhere are build inputs in `src/packaging.lock.json`: official Node v22.22.3 binaries for five targets, postject 1.0.0-alpha.6 for single-executable injection, and three independent native-format validators (pefile 2024.8.26, macholib 1.16.3, altgraph 0.17.4). Every archive and executable is SHA-256-checked before use, and none of it is committed — it is downloaded into a caller-selected temporary cache at build time only.

## The 118KB frozen exam

`BENCHMARK.md` is 118,126 bytes of pass bar: 70 gates, B1–B70, grown one round at a time between Aug 24 and Sep 5, 2026. Implementers may not edit it; the reviewer owns it, and every extension explicitly must not delete, rewrite, or weaken an earlier gate. The sourcing evaluator was frozen and then re-frozen three times by errata — E1, E2, and E3, all on Sep 15, 2026 — because the reviewer kept finding wording problems. `docs/BENCHMARK-sourcing-v4.md` still opens with the E3 re-freeze after release revision `72dad4e`.

## NOTICE names ghosts

The NOTICE file attributes ports to JobOS files like `src/profiles.js`, `src/jobs.js`, `src/tracking.js`, and `src/db.js`. Not one of those files exists in this repo — they are the JobOS-side names. The attribution maps concepts across two codebases (profile creation, dedupeKey, fit scoring, persistence), not files. Anyone grepping this repo for them finds only comments saying where the ideas came from.

## A job board named ohshi

The one live data source integrated here is ohshi.work. The adapter obeys the site's robots policy, and a policy denial means zero content requests — asserted offline by a frozen egress-denial test. Every stored record carries a frozen CC BY 4.0 attribution object (`ohshiAttribution` in `src/discovery.js`), the live result limit is frozen at 25, and the whole mission is governed by the thrice-refrozen evaluator above.
