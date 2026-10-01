# Cleanup opportunities

Active contributors: Logani Bangun

## Purpose

This page records source-backed cleanup opportunities found while writing the
[Background](background) pages. Every item below was reproduced with a
read-only command against the working tree; nothing was changed outside
`droid-wiki/`. Items are framed as options, not directives, and each names the
exact evidence so a reviewer can re-run it.

Snapshot: branch `fix/profile-import-recovery` at HEAD `a40a19b`
(2026-09-30). Repository root for every path below:
`/home/pb_logani/projects/Jobsss plugins/jobsss`.

**What this page deliberately does not do.** It does not claim dead code without
proof, does not propose edits to frozen documents, and does not propose
behavioral changes to reviewer-owned tests. Where a finding is a
documentation-currency issue, it says so rather than calling it a defect.

## Summary

| # | Finding | Severity | Kind |
| --- | --- | --- | --- |
| 1 | [Tool-count drift across README, TECHNICAL.md, and the architecture diagram](#1-tool-count-drift-across-readme-technicalmd-and-the-architecture-diagram) | Medium | Documentation drift |
| 2 | [Trusted decision-action count drift (12 vs 13)](#2-trusted-decision-action-count-drift-12-vs-13) | Low | Documentation drift |
| 3 | [Complexity hotspots measured in `src/`](#3-complexity-hotspots-measured-in-src) | Medium | Maintainability |
| 4 | [Unused import of the IR LaTeX renderer in `src/documents.js`](#4-unused-import-of-the-ir-latex-renderer-in-srcdocumentsjs) | Low | Dead binding (proven) |
| 5 | [Point-in-time reports predate the latest runtime slices](#5-point-in-time-reports-predate-the-latest-runtime-slices) | Low | Documentation currency |
| 6 | [Product version on this branch precedes the `v0.1.1` tag](#6-product-version-on-this-branch-precedes-the-v011-tag) | Low | Verify on merge |
| — | [Positive checks and non-findings](#positive-checks-and-non-findings) | — | No action |

## 1. Tool-count drift across README, TECHNICAL.md, and the architecture diagram

**What is wrong.** The advertised MCP tool count disagrees across three
surfaces, and the authoritative count (61) is in none of them.

**Evidence.**

- `src/mcp.js` registers 61 tools. Reproduce:
  `grep -oP "^  tool\('\K[a-z_]+" src/mcp.js | wc -l` → `61`.
- `README.md:123` links the tool reference through the anchor
  `TECHNICAL.md#mcp-tool-reference-57-tools` — a stale `57`.
- `README.md:113` embeds `docs/jobsss-architecture.svg`, whose generated text
  (from `docs/jobsss-architecture.mmd:19`) reads `MCP stdio server 'jobsss'<br/>47
  tools · JSON-RPC 2.0` — a stale `47` displayed inside the README's own
  architecture figure.
- `TECHNICAL.md:156` heads the section `## MCP tool reference (57 tools)`.
- Within that section, the `<details>` groups enumerate **55** distinct tool
  names. Reproduce:
  `awk 'NR>=156 && NR<=232' TECHNICAL.md | grep -oP '`\K[a-z_]+' | grep -v '^tools$' | sort -u | wc -l`
  → `55`.
- `TECHNICAL.md:232` closes the section with "`47` is the entire advertised
  surface" — a third value on the same page.
- Six registered tools are absent from the tool-reference listing:
  `archive_profile`, `restore_profile`, `list_contact_discoveries`,
  `list_preparation_batches`, `prepare_applications_batch`, and
  `record_contact_discovery`. Reproduce:
  `comm -23 <(grep -oP "^  tool\('\K[a-z_]+" src/mcp.js | sort) <(awk 'NR>=156 && NR<=232' TECHNICAL.md | grep -oP '`\K[a-z_]+' | grep -v '^tools$' | sort -u)`.
  Two of those (`prepare_applications_batch`, `record_contact_discovery`) appear
  elsewhere in `TECHNICAL.md` prose; `archive_profile`, `restore_profile`,
  `list_contact_discoveries`, and `list_preparation_batches` have zero hits in
  the file.

**Impact.** `TECHNICAL.md`'s tool reference is the target of the README's
"Tool reference" link. A reader — or an agent host deriving expectations from
docs — sees 57, 55, 47, and 61 depending on where they look, and four shipped
tools are undocumented on the reference page.

**Suggested next step (outside this task's scope).** Regenerate the count, the
anchor, and the enumeration from the `TOOLS` array in `src/mcp.js`, and update
`docs/jobsss-architecture.mmd` plus its generated SVG together so the figure and
its source do not diverge. Keep the README anchor text in sync with the
`TECHNICAL.md` heading.

## 2. Trusted decision-action count drift (12 vs 13)

**What is wrong.** The architecture diagram states 12 human decision actions;
`src/authority.js` defines 13.

**Evidence.**

- `docs/jobsss-architecture.mmd:36`:
  `Human["Human operator<br/>bin/jobsss decide · 12 actions<br/>id + revision + contentHash"]`.
  The generated `docs/jobsss-architecture.svg` contains the same `12 actions`
  text.
- `src/authority.js` `TRUSTED_DECISION_ACTIONS` lists 13:
  `proof.verify`, `artifact.approve`, `artifact.review_visual`,
  `artifact.reject`, `contact.approve`, `contact.suppress`, `story.verify`,
  `story.retire`, `debrief.record`, `debrief.correct`, `outreach.sent`,
  `outreach.outcome`, `application.observe_status`. Reproduce:
  `node -e "import('./src/authority.js').then(m=>console.log(m.TRUSTED_DECISION_ACTIONS.length))"`
  → `13`.

**Impact.** A reader of the diagram underestimates the authority surface by one
action. The diagram is otherwise the clearest statement of the human-authority
boundary, so the error is in a prominent place.

**Suggested next step.** Either update the diagram text or derive the count from
`TRUSTED_DECISION_ACTIONS` when regenerating the figure.

## 3. Complexity hotspots measured in `src/`

**What is wrong.** Nothing is broken; the four largest modules concentrate
several responsibilities and are also the most-churned files, which makes
review and change risk higher than average.

**Evidence — measured line counts (`wc -l src/*.js`):**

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

Across 26 modules the average is about 554 lines, so `src/discovery.js` is nearly
three times the average. The same files dominate churn (from
[By the numbers](by-the-numbers)): `src/domain.js` 24 touches, `src/mcp.js`
21, `src/workflows.js` 17, `src/discovery.js` 17, `src/relationships.js` 14.

`src/discovery.js` in particular now holds at least four separable concerns in
one file: URL/IP safety, the robots policy engine and cache, the Greenhouse and
ohshi ATS adapters, and saved-search discovery orchestration. `src/domain.js`
similarly mixes profile orchestration, intake, scoring wiring, lifecycle, and
readback.

**Impact.** Large, high-churn modules are where a future change is most likely to
regress a frozen behavior (the discovery module sits inside the frozen B-bar and
the sourcing rubric). Reviewing a 1,575-line diff-free file takes more effort
than reviewing a focused module.

**Suggested next step, with a caution.** If this is pursued, extract cohesive
sub-concerns behind the existing exported seams — for example pulling the robots
policy engine out of `src/discovery.js` — while preserving the static egress
invariant (one `await fetchImpl(` call site) and the module-private status of
`fetchPublicResource` that sourcing check #6 and D6 depend on. This is a
behavior-preserving refactor, not a feature change; the frozen bars
(`BENCHMARK.md`, `tests/jobsss-*.test.mjs`, `RESUME_REBUILD.md`, and the
sourcing tests) must stay green and unedited.

## 4. Unused import of the IR LaTeX renderer in `src/documents.js`

**What is wrong.** `src/documents.js:10` imports `renderResumeDocument` from
`./resume-ir-latex.js`, but the binding is never used.

**Evidence.** Reproduce:
`grep -rn "renderResumeDocument" src/` → exactly two hits: the import in
`src/documents.js:10` and the `export function renderResumeDocument` definition
in `src/resume-ir-latex.js:199`.

- No call site exists in `src/` (verified by the same scan) and none in `tests/`
  (verified by `grep -rn "renderResumeDocument" tests/` → no hits).
- The imported module has no top-level side effects that the import would be
  needed for: `src/resume-ir-latex.js` declares constants and functions only
  (its first 30 lines contain no executable statements besides declarations).
- `renderLatexPdf` from `src/resume-latex.js` *is* used (`src/documents.js:642`),
  so this is specific to the IR renderer binding.
- `src/resume-ir-latex.js` itself is still listed in the standalone bundle
  (`src/sea-build.js:69`), so removing the import would not drop the module from
  the release.

**Impact.** Low. It is a lint-level dead binding, but it is the kind of thing
that makes a reviewer re-derive whether the canonical IR→LaTeX path is still
wired in — especially because the frozen `RESUME_REBUILD.md` RR-13 bar expects a
LaTeX compile. Current first-class resume export routes through the browser
adapter (`src/documents.js:641`), so the unused import is a leftover.

**Suggested next step.** Drop the unused import, and if the IR→LaTeX path is
meant to remain reachable, document where it is invoked (today it appears to be
retained for the frozen rebuild harness rather than for the product path).
Confirm the decision before removing anything else; do not delete the renderer
module without checking the frozen bar.

## 5. Point-in-time reports predate the latest runtime slices

**What is wrong.** `E2E_REPORT.md` and `DEFECT_LEDGER.md` are dated 2026-09-21
and describe the runtime as it was then; three later runtime slices (2026-09-24
and 2026-09-25) changed resume rendering and resume designs. The reports are
accurate for their date but are not current behavior.

**Evidence.**

- `E2E_REPORT.md` is headed "Date: 2026-09-21" and its gate matrix cites native
  evidence as "62,474-byte JSON, SHA-256
  `e10f723d6d61a46d8a53255fbd0adb4bf0be8f2c7c054a26d3e2382b387f090f`".
- The committed `evidence/native-validation.json` is also 62,474 bytes but hashes
  to `ea66757c542bcc929c8435d587684b7aa9b56982171ca904d51274a769801754`
  (`sha256sum evidence/native-validation.json`). The difference is expected: the
  2026-09-24 and 2026-09-25 refreshes regenerated the artifact.
- `DEFECT_LEDGER.md` is dated 2026-09-21 and still lists D-10 and D-12 as
  `OPEN / HARNESS` and `OPEN / PLATFORM` on Windows, and D-13 as
  `OPEN / COSMETIC`.
- The later slices are recorded in `RELEASE_REPORT.md` and
  `PRODUCTIZATION_REVIEW.md` as "first-class resume slice" (2026-09-24) and
  "resume-design slice" (2026-09-25).

**Positive check.** The evidence-currency invariant currently holds where it
matters: both `RELEASE_REPORT.md` and `PRODUCTIZATION_REVIEW.md` cite
`ea66757c…`, which is the artifact's real hash, so frozen B70's cited-hash check
is satisfied on this snapshot.

**Impact.** Low, but a reader who treats `E2E_REPORT.md` as current will expect
`e10f723d…` and a renderer split that has since changed.

**Suggested next step.** Leave the frozen/point-in-time reports as they are, and
point readers to the wiki's [Background](background) pages and the
current `compat/matrix.json` for behavior that has moved on. If a short
"historical snapshot" banner is wanted, that is an owner decision, not a wiki
edit.

## 6. Product version on this branch precedes the `v0.1.1` tag

**What is wrong (possibly intended).** On this branch, `plugin.json` declares
version `0.1.0`, while the repository has a `v0.1.1` tag whose tree declares
`0.1.1`.

**Evidence.**

- `git tag` lists `v0.1.0` and `v0.1.1`.
- `git show v0.1.1:plugin.json | grep version` → `"version": "0.1.1"`.
- `git show HEAD:plugin.json | grep version` → `"version": "0.1.0"`, and
  `node -e "console.log(require('./plugin.json').version)"` → `0.1.0`.
- The bump commit is `180d91f "Bump JobSSS product version for recovery
  release"`, which is **not** an ancestor of HEAD
  (`git merge-base --is-ancestor 180d91f HEAD` fails).
- The session snapshot shows the branch is 12 commits behind
  `origin/fix/profile-import-recovery`.

**Impact.** Low and possibly self-resolving: this looks like branch state rather
than a release defect. It matters only because `plugin.json` is the "sole
authority for the JobSSS product version" (`src/version.js`) and any version
change invalidates the native evidence under the currency rule.

**Suggested next step.** Confirm the `0.1.1` bump is present after the branch
catches up to its remote, and regenerate/re-verify `evidence/native-validation.json`
if the version differs after merge. No action is needed while the branch is
behind its remote.

## Positive checks and non-findings

These were verified and need no action; recording them prevents a later reader
from re-litigating them:

- **No TODO/FIXME/HACK/XXX markers in `src/`.** `grep -rn "TODO\|FIXME\|HACK\|XXX" src/ | wc -l`
  → `0`. The runtime carries no unresolved-work comments.
- **Native evidence matches both reports.** `sha256sum evidence/native-validation.json`
  → `ea66757c…`, the value cited in `RELEASE_REPORT.md` and
  `PRODUCTIZATION_REVIEW.md` (frozen B70's cited-hash requirement).
- **No unproven dead code.** The only dead binding found is the single unused
  import in finding 4. No other module was asserted dead because none was proven
  unused; `src/resume-ir-latex.js`, for example, is still in the standalone
  bundle list and is retained for the frozen rebuild bar even though the product
  path does not call it.
- **Frozen documents were not edited.** This page and the `background/` pages
  are additive wiki content. `BENCHMARK.md`, `tests/jobsss-*.test.mjs`,
  `RESUME_REBUILD.md`, `RESUME_PARITY.md`, `JOURNEY_RESUME.md`,
  `docs/BENCHMARK-sourcing-v1.md`–`v4.md`, and the reviewer-owned `tests/quality-*.mjs`
  scripts are untouched.

## Verification commands

Run from the repository root
(`/home/pb_logani/projects/Jobsss plugins/jobsss`):

```bash
# Tool counts
grep -oP "^  tool\('\K[a-z_]+" src/mcp.js | wc -l                    # 61
grep -n "mcp-tool-reference-57-tools" README.md                      # stale 57 anchor
grep -n "47 tools" docs/jobsss-architecture.mmd docs/jobsss-architecture.svg
grep -n "MCP tool reference" TECHNICAL.md                            # says 57
awk 'NR>=156 && NR<=232' TECHNICAL.md | grep -oP '`\K[a-z_]+' | grep -v '^tools$' | sort -u | wc -l   # 55 names
grep -n "entire advertised surface" TECHNICAL.md                     # says 47

# Decision actions
grep -n "12 actions" docs/jobsss-architecture.mmd
node -e "import('./src/authority.js').then(m=>console.log(m.TRUSTED_DECISION_ACTIONS.length))"   # 13

# Complexity
wc -l src/*.js | sort -n | tail -12

# Dead binding
grep -rn "renderResumeDocument" src/ tests/

# Evidence currency
sha256sum evidence/native-validation.json                            # ea66757c...
```

## Source files

Repository root: `/home/pb_logani/projects/Jobsss plugins/jobsss`

| Path | Why it appears here |
| --- | --- |
| `src/mcp.js` | Authoritative tool registry (61 tools). |
| `README.md`, `TECHNICAL.md`, `docs/jobsss-architecture.mmd`, `docs/jobsss-architecture.svg` | The stale 57/55/47 tool-count surfaces. |
| `src/authority.js` | The 13 trusted decision actions. |
| `docs/jobsss-architecture.mmd`, `docs/jobsss-architecture.svg` | The stale "12 actions" text. |
| `src/discovery.js`, `src/domain.js`, `src/workflows.js`, `src/relationships.js` | Measured complexity hotspots. |
| `src/documents.js`, `src/resume-ir-latex.js`, `src/sea-build.js` | Unused import and its bundled module. |
| `E2E_REPORT.md`, `DEFECT_LEDGER.md` | Point-in-time reports (2026-09-21). |
| `RELEASE_REPORT.md`, `PRODUCTIZATION_REVIEW.md`, `evidence/native-validation.json` | Evidence-currency check (currently consistent). |
| `plugin.json`, `src/version.js` | Product-version authority and the `v0.1.1` tag observation. |

## Related pages

- [Background index](background)
- [Design decisions](background--design-decisions)
- [Sourcing mission](background--sourcing-mission)
- [Resume rebuild](background--resume-rebuild)
- [By the numbers](by-the-numbers)
- [Lore](lore)
- [MCP server](systems--mcp-server)
- [Contracts](systems--contracts)
