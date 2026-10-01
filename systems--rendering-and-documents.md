# Rendering and documents
Active contributors: Logani Bangun

## Purpose

JobSSS turns source profile facts and an archived posting into evidence-linked application documents. Resume PDFs use a local browser because the layout is measured before printing. Cover letters and notes use a dependency-free native PDF writer, with optional LaTeX support.

## Key abstractions

| Abstraction | Role |
| --- | --- |
| `src/resume-compiler.js` | Builds the canonical resume document, claim ledger, and requirement coverage records. |
| `src/resume-document.js` | Parses legacy and ordinary Markdown, selects achievements, and creates text or block output. |
| `src/resume-browser.js` | Produces design HTML, checks Letter layout, and prints a searchable one-page resume with local Chrome or Edge. |
| `src/documents.js` | Keeps applicant copy separate from proof metadata and writes PDFs under `PLUGIN_DATA`. |
| `src/domain.js` | Reports renderer capability and reads persisted resume QA state. |

## How it works

```mermaid
flowchart LR
  A[Resume source + archived posting] --> B[Parse source and posting]
  B --> C[Canonical document + claim ledger]
  C --> D[Requirement coverage spans]
  D --> E[HTML design: navy, editorial, or scan]
  E --> F[Local Chrome or Edge print]
  F --> G[Searchable Letter PDF + layout QA]
  C --> H[Other material content and blocks]
  H --> I[Optional LaTeX probe]
  I --> J{LaTeX available?}
  J -- yes --> K[LaTeX PDF]
  J -- no --> L[Native renderPdf]
  K --> M[Material PDF]
  L --> M
```

`postingRequirements` in `src/resume-compiler.js` extracts requirement bullets, priorities, and source line numbers from the archived posting. `compileResumeDocument` parses the profile, then creates claims with source quotes, owner IDs, source matches, original line pointers, and verification state. It selects source-backed achievements, builds the target ledger, and attaches requirement evidence IDs and status. The resulting nodes are the canonical content boundary for renderers. `stableStringify` gives the IR a stable serialization, and `canonicalResumeSource` identifies the normalized source format before legacy migration is attempted.

The companion functions in `src/resume-document.js` handle source shapes that the canonical compiler does not receive directly. `parseResumeSource` accepts normalized, labelled, and reasonable unlabeled Markdown variants. `selectAchievements` ranks evidence without promoting unselected source prose. `focusLine` adds a truthful target line when preferences and job data support it. `composeResume` returns applicant-facing Markdown, while `resumeBlocks` returns structured blocks for rendering.

The resume path is deliberately separate from the other-material path. `resumeHtml` renders the canonical IR into one of three designs: navy, editorial, or scan. `detectResumeRenderer` looks only for a local Chrome or Edge executable, including `JOBSSS_RESUME_BROWSER`. `renderResumeBrowser` writes a temporary local HTML file, measures the actual boxes at Letter printable width, and rejects overflow or unreadable body text before printing. It then checks for exactly one Letter page and a searchable text mapping. Missing Chrome or Edge raises `resume_renderer_unavailable`; native rendering cannot silently replace this resume path.

For cover letters and notes, `renderPdf` in `src/documents.js` writes a dependency-free searchable PDF with 44-point Letter margins. It wraps text, paginates long sources, emits embedded Unicode mappings for supported characters, and preserves a single-column reading order. `exportPdf` hashes the bytes, writes `document-<sha256>.pdf` below `PLUGIN_DATA`, and refuses to replace a different file at the same path.

LaTeX is optional, not the primary canonical resume renderer. `src/resume-latex.js` exposes `latexAvailable` and `renderLatexPdf`; `documents.js` calls `renderLatexPdf` only when no canonical IR document is supplied, then falls back to `renderPdf` if Tectonic or Liberation fonts are unavailable. `src/resume-ir-latex.js` provides `latexPrerequisites` and `renderResumeDocument` for canonical IR rendering, but `exportPdf` does not call it. The frozen resume rebuild does not require Chromium, LaTeX, or npm. The read-only quality checks in `tests/quality-resume-rebuild.mjs` and `tests/quality-resume-parity.mjs` protect rebuild and parity evidence.

Copy hygiene is enforced before rendering. `supportedAchievement` removes proof IDs, audit caveats, posting inventories, and internal review notes. `buildResumeMaterial` compiles only source-linked resume facts. `resumeCopy` excludes proof IDs, posting inventories, and human-review notes. `coverLetterCopy` selects supported contributions and never copies posting requirements as candidate claims. QA data is persisted with the artifact: `inspectResumeQa` reports the stored renderer, page count, page size, layout measurements, searchable-text status, and review-gate state. It does not turn a PDF into an approved or externally submitted application.

Determinism reaches content and artifact identity. Stable IR serialization and content hashes mean unchanged inputs and formatting-only regeneration produce the same identity and bytes. `src/workflows.js` uses the canonical IR, ledger, selected proof IDs, and proof usage to derive `contentHash`, then derives the artifact identity from that hash. Repeated generation reuses review state; changed content receives a new artifact rather than inheriting approval.

## Integration points

`src/workflows.js` calls `buildResumeMaterial` from the `tailorResume` path, builds coverage, and sends canonical resume IR to `exportPdf`. Design comparison runs the same content through all three browser designs. `src/domain.js` exposes `doctor.resumeRenderer` and `inspectResumeQa`. Persistence keeps source, proofs, resume data, exports, and review status under `PLUGIN_DATA`; see [Persistence](systems--persistence).

## Entry points for modification

Change parsing, claim ownership, selection, or canonical content in `src/resume-compiler.js` and `src/resume-document.js` first. Change resume visual treatment or browser layout checks in `src/resume-browser.js`; change cover-letter or native PDF behavior in `src/documents.js`. Keep the frozen quality checks read-only and update related evidence when runtime bytes change.

## Key source files

| File | What to inspect |
| --- | --- |
| `src/resume-compiler.js` | Posting extraction, claims, ledger, canonical IR, stable hashing. |
| `src/resume-document.js` | Markdown parsing, achievement selection, composition, block generation. |
| `src/resume-browser.js` | Browser detection, HTML designs, Letter layout and PDF QA. |
| `src/documents.js` | Applicant copy filters, native PDF writer, export identity and storage. |
| `src/resume-latex.js` | Optional block-based Tectonic renderer and fallback behavior. |
| `src/resume-ir-latex.js` | Optional canonical-IR LaTeX renderer and typed prerequisites. |
| `src/workflows.js` | Tailoring, coverage, artifact hashing, and approval-preserving reuse. |
| `src/domain.js` | Doctor capability data and `inspectResumeQa`. |

## Related pages

- [Application materials](features--application-materials) — user-facing material creation.
- [Profile and proof](features--profile-and-proof) — source documents and evidence ownership.
- [Batch preparation](features--batch-preparation) — repeated tailoring across jobs.
- [Architecture](overview--architecture) — the two-renderer split.
- [Configuration](reference--configuration) — `JOBSSS_RESUME_BROWSER`.
- [Resume rebuild](background--resume-rebuild) — the reasons for the current pipeline.
- [MCP tool reference](api--tool-reference) — document and QA tool calls.
