# Application materials
Active contributors: Logani Bangun

## Purpose

JobSSS turns an imported profile and archived job posting into reviewable application drafts without inventing candidate facts. It keeps candidate-facing copy separate from coverage, proof, and review metadata, and it never sends an application or opens an employer site.

## Key abstractions

| Abstraction | Meaning |
| --- | --- |
| Canonical resume document | Typed intermediate representation (IR), canonical Markdown, source-linked claim ledger, and target coverage produced by `/home/pb_logani/projects/Jobsss plugins/jobsss/src/resume-compiler.js`. |
| Claim ledger | Per-claim source quote, owner ID, role or project association, original and normalized source-line pointers, verification state, and revision selection. |
| Resume draft artifact | A separately retained, human-reviewable resume or cover-letter draft written through `/home/pb_logani/projects/Jobsss plugins/jobsss/src/workflows.js`. |
| Requirement coverage | Archived-posting requirements with source lines, priority, evidence IDs, and `direct`, `adjacent`, `unsupported`, or `unknown` status. |
| Design variant group | Three PDF artifacts with one shared canonical content hash, persisted as variants of the same content revision. |

## How it works

The resume flow starts from the profile source held under `PLUGIN_DATA`. A normalized source goes directly to the compiler. A labelled or ordinary Markdown legacy source is projected into a source-linked draft; the imported original remains intact. Inferred original-line matches are marked `inferred_legacy_projection` and their transformation is marked `legacy_projection`, so they need human review.

```mermaid
flowchart LR
  A[Profile source] --> B[Canonical document]
  B --> C[Claim ledger]
  C --> D[Requirement coverage]
  D --> E[Design render]
  E --> F[Local browser print]
  F --> G[PDF QA]
  G --> H[Human review]
```

`tailor_resume` and `revise_resume` use the canonical route. The compiler accepts normalized, labelled, and ordinary Markdown resume inputs through `/home/pb_logani/projects/Jobsss plugins/jobsss/src/documents.js` and `/home/pb_logani/projects/Jobsss plugins/jobsss/src/resume-compiler.js`. It requires a candidate name and application contact. The selected `contactEmail` replaces the address in the application draft. A `locationNote` is allowed only as a verified, short `Open to …` phrase; it is not inferred from the posting.

Every rendered applicant statement links back to a claim. Claims retain their source quote, source owner ID, and original line where available. Role and project ownership are inspectable in the IR and ledger, preventing a project item from being attributed to an unrelated role. `revise_resume` accepts only source-backed achievement or project-item claim IDs in `excludeClaimIds` and `preferClaimIds`. It rejects free-form or foreign claims with a typed error. Excluding a claim suppresses it only in the new draft; preferring one changes selection rank. Earlier truthful drafts remain separate rather than being overwritten.

Use `inspect_resume_requirements` before tailoring to read the exact archived requirement text, its source line, and its `required`, `preferred`, or `contextual` priority. The compiler then exposes coverage for each requirement. Direct coverage means the source wording establishes it. Adjacent coverage identifies related evidence without claiming the full requirement. Unsupported and unknown requirements remain gaps rather than being converted into resume language.

The design catalog from `list_resume_designs` contains Navy Professional (`navy`), Editorial Serif (`editorial`), and Quick Scan (`scan`). `tailor_resume` and `render_resume` accept these styles. `compare_resume_designs` generates all three PDF variants from one canonical content revision, checks that they share one content hash, and declares no winner. `list_resume_design_variants` reads the persisted group. `select_resume_design` stores only a local preference; it does not attest that the selected draft was used, submitted, or successful.

Resume PDF output is browser-only. `/home/pb_logani/projects/Jobsss plugins/jobsss/src/resume-browser.js` detects local Chrome or Edge, including an executable named by `JOBSSS_RESUME_BROWSER`. `doctor.resumeRenderer` reports the capability. If it is absent, resume rendering fails as `resume_renderer_unavailable`; the native PDF renderer cannot substitute for resumes. The browser prints plugin-generated local HTML at Letter printable width, then verifies bounds, a one-page Letter PDF, and a searchable-text mapping. `inspect_resume_qa` returns the stored renderer, page data, layout QA, and review-gate state. Visual review and content approval are separate human decisions; approval blocks absent PDF QA and unverified cited proof.

Cover letters follow a narrower path. `draft_cover_letter` selects grounded proof contributions and does not restate a posting requirement as a candidate claim. A cover letter requested as PDF uses the native renderer in `/home/pb_logani/projects/Jobsss plugins/jobsss/src/documents.js`, not the resume browser path.

Reusable answers are local drafts. `save_answer` requires profile-owned proof IDs and either produces their exact proof summaries or accepts that exact wording. Its allowed `sensitivity` values are `public`, `personal`, `sensitive`, and `restricted`; invalid values fail as `invalid_sensitivity`. Allowed `reuseScope` values are `global`, `employer_specific`, and `never_auto_fill`; invalid values fail as `invalid_reuse_scope`. `list_answers` retains current and historical drafts, while `match_answers` suggests matching unverified drafts only. Neither tool auto-fills a form or sends content.

Applicant copy generated by `resumeCopy` and `coverLetterCopy` in `/home/pb_logani/projects/Jobsss plugins/jobsss/src/documents.js` excludes proof identifiers, posting inventories, preferences, and human-review or internal notes. Identical regeneration preserves the existing artifact. Formatting-only preference changes therefore reproduce the same file, while a truthful content preference revision creates a distinct retained revision.

## Integration points

- The MCP tool schemas and dispatch live in `/home/pb_logani/projects/Jobsss plugins/jobsss/src/mcp.js`.
- Public inspection and rendering entry points are in `/home/pb_logani/projects/Jobsss plugins/jobsss/src/domain.js`.
- The browser capability setting is documented in [Configuration](reference--configuration).
- Batch-level tailoring uses the same material workflow; see [Batch preparation](features--batch-preparation).
- Approval authority is described in [Authority](systems--authority), and the review sequence is described in [Pipeline and review](features--pipeline-and-review).

## Entry points for modification

Change canonical parsing, claims, requirement semantics, or revision selection in `/home/pb_logani/projects/Jobsss plugins/jobsss/src/resume-compiler.js`. Change profile-source interpretation and applicant-copy filtering in `/home/pb_logani/projects/Jobsss plugins/jobsss/src/resume-document.js` and `/home/pb_logani/projects/Jobsss plugins/jobsss/src/documents.js`. Keep resume browser rendering distinct from native rendering, and retain source ownership and typed failures when extending workflow behavior.

## Key source files

| File | Responsibility |
| --- | --- |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/src/resume-compiler.js` | Compiles the canonical resume, ledger, source-line links, requirements, and coverage. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/src/resume-document.js` | Parses ordinary Markdown resume facts and selects source achievements. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/src/documents.js` | Migrates legacy input, filters applicant copy, and exports document PDFs. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/src/resume-browser.js` | Defines designs and performs local-browser resume PDF rendering and QA. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/src/workflows.js` | Creates material drafts, variants, cover letters, and reusable answers. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/skills/jobsss/references/resume-workflow.md` | Documents the local resume review workflow and safety boundaries. |

## Related pages

- [Profile and proof](features--profile-and-proof)
- [Rendering and documents](systems--rendering-and-documents)
- [Architecture](overview--architecture)
- [Getting started](overview--getting-started)
- [MCP tool reference](api--tool-reference)
- [Resume rebuild](background--resume-rebuild)
