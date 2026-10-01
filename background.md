# Background

Active contributors: Logani Bangun

## Purpose

This section explains **why** JobSSS is shaped the way it is. The rest of the
wiki describes what the plugin does today; these pages document the design
decisions, the sourcing mission, and the resume rebuild that produced those
behaviors, including the frozen pass bars and the corrections that shaped them.

A recurring rule applies to every page here: **historical evidence is not
current behavior.** Several frozen documents (`RESUME_REBUILD.md`,
`JOURNEY_RESUME.md`, `RESUME_PARITY.md`, `docs/BENCHMARK-sourcing-v1.md` through
`v4.md`, the `tests/quality-*.mjs` scripts, and the four sourcing manifest
versions) record what was accepted at a point in time. Where the product has
since moved on, these pages say so explicitly rather than presenting the old
bar as today's behavior. None of the frozen documents may be edited.

## Rationale pages

| Page | Question it answers | Primary evidence |
| --- | --- | --- |
| [Design decisions](background--design-decisions) | Why is JobSSS standalone, single-root, human-authoritative, deterministic, adapter-thin, label-honest, and byte-reproducible? | `NOTICE`, `AGENTS.md`, `BENCHMARK.md`, `src/authority.js`, `src/packaging.js`, `src/packaging.lock.json` |
| [Sourcing mission](background--sourcing-mission) | How does public job sourcing stay policy-compliant, attributable, and honestly bounded? | `src/discovery.js`, `docs/BENCHMARK-sourcing-v1.md`–`v4.md`, `evaluation/`, `tests/sourcing-*.test.mjs` |
| [Resume rebuild](background--resume-rebuild) | How did resume output become an evidence-first compiler with grounded claims, source-linked requirements, and multiple designs? | `src/resume-compiler.js`, `src/documents.js`, `src/resume-browser.js`, `RESUME_REBUILD.md`, `RESUME_PARITY.md`, `JOURNEY_RESUME.md` |
| [Cleanup opportunities](cleanup-opportunities) | What verified source-level drift or complexity deserves attention next? | Repository-wide scans recorded on that page |

The chronological narrative that connects these pages is in [Lore](lore);
the measured counts are in [By the numbers](by-the-numbers).

## Source files

Repository root: `/home/pb_logani/projects/Jobsss plugins/jobsss`

| Path | Role |
| --- | --- |
| `NOTICE` | MIT attribution for the JobOS behavior ported into the runtime. |
| `BENCHMARK.md` | Frozen Gate 0 pass bar (B1–B70). Never edited by implementers. |
| `AGENTS.md` | Repository invariants, including the evidence-currency rule. |
| `docs/BENCHMARK-sourcing-v1.md` … `v4.md` | Four frozen sourcing evaluator versions (v4 is the final frozen version). |
| `RESUME_REBUILD.md` | Frozen recruiter-ready resume rebuild bar (RR-01–RR-14 plus negative controls). |
| `RESUME_PARITY.md` | Frozen resume parity bar (QRP-C1–C8). |
| `JOURNEY_RESUME.md` | Frozen synthetic live resume journey bar (JR-J1–JR-J10). |
| `PRODUCTIZATION_REVIEW.md`, `RELEASE_REPORT.md` | Historical review and release evidence, explicitly labeled as prior-candidate evidence. |
| `CRITIQUE_3.md`, `CRITIQUE_4.md` | Reviewer iteration records (integrity grounding and native evidence). |
| `E2E_REPORT.md`, `DEFECT_LEDGER.md` | Point-in-time end-to-end evidence (2026-09-21) and the defect ledger that came with it. |

## Related pages

- [Overview](overview)
- [Architecture](overview--architecture)
- [Glossary](overview--glossary)
- [Authority](systems--authority)
- [Packaging and release](systems--packaging-and-release)
- [Rendering and documents](systems--rendering-and-documents)
- [Discovery and sourcing](features--discovery-and-sourcing)
- [Cleanup opportunities](cleanup-opportunities)
