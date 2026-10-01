# Resume rebuild

Active contributors: Logani Bangun

## Purpose

Resume output is the highest-stakes artifact JobSSS produces. A resume that
invents a metric, leaks the target company into candidate copy, or silently
drops a requirement is worse than no resume. The resume rebuild replaced
per-material rendering with an evidence-first compiler: source resume text and
target intelligence go in, a typed intermediate representation (IR) plus a claim
ledger come out, and every renderer consumes that IR instead of re-parsing prose.

This page explains the compiler, claim grounding, source-linked requirements,
the renderer split, and the three frozen pass bars. It also separates the frozen
bars' historical engine expectations from the current first-class path.

Repository root for every path below: `/home/pb_logani/projects/Jobsss plugins/jobsss`

## The canonical compiler

**Decision.** One compiler owns the boundary between source resume, target
intelligence, and candidate-facing copy. Renderers never re-parse the source.

**Evidence.**

- `src/resume-compiler.js` is titled "Evidence-first resume compiler" and states
  it "deliberately returns a typed IR and ledger; renderers must consume that IR
  and never re-parse the source Markdown."
- `src/resume-document.js` holds structured resume facts and states "Tailoring
  selects achievement bullets once; renderers must not re-parse prose."
- The frozen `RESUME_REBUILD.md` §6 fixes the product→bundle export contract:
  - `ir.json`: `{schemaVersion, designId, candidateName, nodes:[{nodeId, type,
    order, text, claimIds, structuralReason, renderPolicy, roleRef}]}`, with
    `type` in a closed set (`header`, `name`, `contact`, `section_heading`,
    `summary`, `role`, `achievement`, `education`, `skills_group`, `skill`,
    `project`, `project_item`, `page_chrome`), strictly ascending `order`, and
    unique `nodeId`.
  - `ledger.json`: `{schemaVersion, profileId, claims:[…], rejected:[…],
    target:{company, title, requirements:[…]}}`.
  - `qa.json`: a deterministic QA record whose frozen check ids cover
    provenance recall, token recall, order, duplicates, links, contact order,
    unicode scan, leakage scan, chronology scan, searchable text, letter
    geometry, overlap, clipping, orphan headings, page breaks, density,
    whitespace bands, IR parity, and determinism — all `ok: true`.
  - `manifest.json`: records design label, candidate commit, input hashes, lane
    transcript and plugin data, and per-render engine, design style, hashes,
    page count, body font size, margins, font closure, and reproducibility.

## Claim grounding

**Decision.** Every rendered claim traces to owned proof. Text that is not in the
source resume cannot appear in candidate-facing copy.

**Evidence — grounded in `src/resume-compiler.js` and `RESUME_REBUILD.md` §4
RR-01:**

- Every IR content node (`summary`, `achievement`, `skill`, `project_item`,
  `education`) carries at least one `claimId` resolving to `ledger.claims`;
  role/heading/contact nodes carry exact source fields or an explicit structural
  reason.
- Every claim carries an exact `sourceQuote` that is a byte-exact substring of
  the frozen profile text, an owner equal to the candidate name, a
  `transformation` in the closed set `{verbatim, shortened, compressed,
  reordered, grammar_only, punctuation_normalization}`, and a `status` in
  `{active, insufficient_evidence, rejected, needs_human_review}` with non-empty
  reasons for non-active statuses. No rejected or insufficient claim's content is
  rendered.
- The token rule (R2) requires every non-whitelist token of a content node to
  appear in the union of its claims' `sourceQuote` tokens. The metric-atom rule
  requires every metric atom in candidate-facing text to appear in the profile's
  metric-atom set, and every claim's own atoms to appear in its quote. The global
  grounding rule (R1) allows only profile tokens, a frozen function-word
  whitelist, frozen heading vocabulary, or page chrome.
- Target intelligence is metadata-only: the frozen forbidden-token sets (§1.6,
  e.g. the target company and title) must appear on no candidate-facing surface,
  and lines beginning `Focus:`, `Target:`, `Tailored for`, or `Prepared for`
  are forbidden in copy.

**Why it matters.** RR-01 is machine-checked *and* reviewer-checked: the reviewer
re-derives two random rendered bullets to their source spans and confirms no
invented employer, title, metric, technology, ownership verb, or outcome. A
negative control suite plants each failure mode (`RR-N1` invents a metric,
`RR-N2` rewrites an ownership verb and moves tokens under the wrong employer,
`RR-N4` drops a claim, `RR-N6` injects hostile glyphs, `RR-N7` reorders
extraction, `RR-N8` appends filler and 2pt "invisible" text) and requires the bar
to flip to `FAIL`. An unfalsifiable evaluator is itself a benchmark failure.

## Source-linked requirements

**Decision.** Requirement coverage is an explicit ledger, not a keyword match.

**Evidence.**

- `ledger.target.requirements` entries carry
  `{requirementId, text, priority: "must"|"preferred", status:
  "direct"|"adjacent"|"unsupported", evidenceIds, reason}`.
- The frozen keyed tables in `RESUME_REBUILD.md` §1.5 define boundary-aware,
  case-insensitive regex groups per requirement and the required status. For
  example posting A's `A-MH1` (`\bkubernetes\b`) must be `direct` or `adjacent`,
  while `A-S1` (`\bfedramp\b` / `\bsoc[ -]?2\b`) must be **`unsupported` with a
  reason** — the honest gap is a pass condition, not a failure.
- Frozen constraints: at least 4 of 5 must items are `direct` and none are
  unsupported; at least 2 preferred items are direct/adjacent; at least 8
  coverage entries total; and at least 70% of rendered bullets' claims appear in
  direct/adjacent `evidenceId` sets.
- The MCP tool `inspect_resume_requirements` exposes the requirement ledger for
  human inspection before a resume is finalized.

## Renderer split: browser for resume PDF, native for other materials

**Decision.** Resume PDF export goes through a local browser print adapter that
is a hard prerequisite; the native renderer stays for other materials and may
never silently substitute for a resume PDF.

**Evidence.**

- `src/resume-browser.js` is titled "Local-only HTML to PDF adapter. It never
  navigates to an employer site." It detects a local Chrome or Edge executable
  (per-platform candidate paths plus an explicit `JOBSSS_RESUME_BROWSER`
  override) and renders plugin-generated local HTML from a `file://` URL.
- If no browser is available, export fails closed with the typed code
  `resume_renderer_unavailable`; it does not fall back to the native renderer.
- `src/documents.js` chooses the path in `exportPdf`: when a canonical validated
  resume document is supplied, it uses `renderResumeBrowser`; other materials
  use the LaTeX path (`src/resume-latex.js`, optional `tectonic` plus Liberation
  fonts) or the native PDF writer (`renderPdf`) as fallback.
- `src/domain.js` reports the capability as `doctor.resumeRenderer`, so a host
  can tell the user before attempting export.
- `AGENTS.md` states the rule directly: "Resume PDF export requires a detected
  local Chrome/Edge executable … Missing browser fails with
  `resume_renderer_unavailable`; the native renderer remains for other materials
  and cannot silently replace a resume PDF."

**History.** The first-class browser path landed 2026-09-24 (`04ac58d`). Earlier
releases rendered resumes natively and, in the frozen rebuild bar, through a
lightweight LaTeX backend. A deterministic IR→LaTeX renderer
(`src/resume-ir-latex.js`, requiring tectonic 0.15.0 and Liberation fonts) and
the optional pretty-LaTeX renderer (`src/resume-latex.js`) remain in the runtime
and the standalone bundle list, but the current first-class resume export routes
through the browser adapter.

## Comparable designs

**Decision.** The same grounded content can be rendered in several designs, each
a first-class option, with no design declared the winner.

**Evidence.**

- `src/resume-browser.js` defines `RESUME_DESIGNS`: `navy` ("Navy
  Professional"), `editorial` ("Editorial Serif"), and `scan` ("Quick Scan"),
  each at version 1 with a description.
- `src/documents.js` resolves the same three style ids for the native renderer,
  so design intent is consistent across engines.
- `tailor_resume` accepts `style` and documents `navy`, `editorial`, or `scan`;
  `format: "pdf"` requires a local Chrome or Edge.
- MCP comparison and selection routes: `list_resume_designs`,
  `compare_resume_designs`, `list_resume_design_variants`, and
  `select_resume_design`. Selecting a design records a **local preference**; the
  tool description states it "does not attest that the resume was submitted or
  used and does not record an application outcome."
- The comparable-designs commit `a40a19b` (2026-09-25) renders the same
  canonical content in every design under one shared content hash, so the
  comparison isolates presentation from content.

## The three frozen pass bars

Three reviewer-owned bars govern resume quality. None may be edited by an
implementer, and none is an average.

| Bar | File | Criteria | Pass condition |
| --- | --- | --- | --- |
| Rebuild | `RESUME_REBUILD.md` | `RR-01`…`RR-14` plus negatives `RR-N1`…`RR-N8` | Every criterion `PASS` for **both** artifacts; every negative `DETECTED`; regression commands exit `0`. |
| Parity | `RESUME_PARITY.md` | `QRP-C1`…`QRP-C8` | All `10.0`; any `0.0` fails. |
| Journey | `JOURNEY_RESUME.md` | `JR-J1`…`JR-J10` | All `9.0`; any `0.0` fails. |

Notable properties:

- **Rebuild** freezes its corpus, inputs, keyed requirement tables, forbidden
  token sets, and negative controls before any product edit. It also freezes a
  hash procedure (`hashes.repo.sha256`, `hashes.evidence.sha256`, `freeze.json`)
  and requires an independent criterion reviewer, SHA-bound visual attestations,
  and a context-free blind reader that scores two unlabeled PDFs (both must score
  ≥ 9.0). There is a recorded correction log (2026-09-18) for `RR-11`, `RR-N6`,
  `C12`, and `RR-13` after a Codevisor audit.
- **Parity** measures gold artifacts from 2026-09-16 and explicitly fails an
  email domain standing in for education, a Focus-only difference counted as
  tailoring, and an orphan `SELECTED ACHIEVEMENTS` bucket.
- **Journey** runs three synthetic people, two live ohshi jobs each, and one PDF
  per job in two different styles (six PDFs total, not twelve). It forbids
  `import_job`, requires live search results, and checks identity integrity,
  chronology, genuine tailoring (Jaccard similarity ≤ 0.80), style distinctness,
  ATS mechanics, truthful density, visual quality, isolation, and the frozen
  regression suite.

## Historical evidence versus current behavior

- **Frozen bars are historical acceptance evidence.** `JOURNEY_RESUME.md`
  (JR-J6) and `RESUME_PARITY.md` (keep-out) name `native` or `tectonic` engines
  and forbid Chrome/Chromium renderer evidence for those specific artifacts, and
  `RESUME_REBUILD.md` (RR-12/RR-13) requires two byte-identical first-class
  engine renders plus a successful LaTeX compile. Those expectations describe
  the artifacts accepted under those bars, not today's default path.
- **Current product behavior.** A resume PDF is rendered by the local browser
  adapter from canonical validated IR, fails closed without a browser, and is
  reported through `doctor.resumeRenderer`. The LaTeX and native renderers remain
  for other materials and for the frozen bars' own harnesses.
- **Current designs.** The three designs (`navy`, `editorial`, `scan`) and the
  comparison/selection tools are the current surface; the frozen bars predate
  the comparable-designs work.

## Timeline (all September 2026)

| Date | Commit | What happened |
| --- | --- | --- |
| 2026-09-14 | `9824974` | Resume copy-fidelity fixes merged. |
| 2026-09-16 | `3143a15` / `bd8e801` | Dated resume model, three looks, optional LaTeX print; `RESUME_PARITY.md` gold artifacts measured. |
| 2026-09-17 | — | `RESUME_REBUILD.md` authored (iteration 0), frozen before product edits. |
| 2026-09-18 | `c868bd3` | Evidence-first IR compiler and deterministic LaTeX added. |
| 2026-09-18 | — | `RESUME_REBUILD.md` correction log recorded after the Codevisor freeze audit. |
| 2026-09-18 | `4331dd7` | Resume-parity merge. |
| 2026-09-24 | `04ac58d` | First-class grounded resume rendering via the local Chrome/Edge adapter. |
| 2026-09-25 | `a40a19b` | Comparable resume designs under one shared content hash. |

## Source files

Repository root: `/home/pb_logani/projects/Jobsss plugins/jobsss`

| Path | Role |
| --- | --- |
| `src/resume-compiler.js` | Evidence-first compiler: typed IR plus claim/requirement ledger. |
| `src/resume-document.js` | Structured resume facts; single bullet selection. |
| `src/resume-browser.js` | Local-only Chrome/Edge HTML→PDF adapter; design definitions; fail-closed capability detection. |
| `src/resume-ir-latex.js` | Deterministic IR→LaTeX renderer (tectonic 0.15.0 + Liberation fonts). |
| `src/resume-latex.js` | Optional pretty-LaTeX PDF; native remains the fallback. |
| `src/documents.js` | Renderer selection in `exportPdf`; native PDF writer; three design styles. |
| `src/domain.js` | `doctor.resumeRenderer` capability reporting. |
| `src/mcp.js` | Resume tools (`inspect_resume_requirements`, `tailor_resume`, `revise_resume`, `render_resume`, `inspect_resume_qa`, design listing/comparison/selection). |
| `RESUME_REBUILD.md`, `RESUME_PARITY.md`, `JOURNEY_RESUME.md` | The three frozen bars. Never edited by implementers. |
| `tests/quality-resume-rebuild.mjs`, `tests/quality-resume-rebuild-negatives.mjs`, `tests/helpers/resume-rebuild-checks.mjs` | Reviewer-owned rebuild harness. |
| `tests/quality-resume-parity.mjs`, `tests/quality-journey-resume.mjs` | Reviewer-owned parity and journey harnesses. |
| `tests/first-class-resume.test.mjs`, `tests/resume-design-variants.test.mjs`, `tests/resume-compiler-regression.test.mjs`, `tests/resume-copy-fidelity-regression.test.mjs` | Scoped regression coverage for the compiler and designs. |

## Related pages

- [Background index](background)
- [Design decisions](background--design-decisions)
- [Sourcing mission](background--sourcing-mission)
- [Rendering and documents](systems--rendering-and-documents)
- [Application materials](features--application-materials)
- [Profile and proof](features--profile-and-proof)
- [Cleanup opportunities](cleanup-opportunities)
