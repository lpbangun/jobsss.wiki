# Interview preparation
Active contributors: Logani Bangun

## Purpose

Interview preparation creates local STAR-story drafts and a repeatable preparation readback. It identifies coverage gaps without claiming that an interview happened, that a story is true, or that a debrief was completed. Verification and retirement remain explicit human decisions.

## Key abstractions

| Abstraction | Meaning |
| --- | --- |
| STAR story | A draft containing required `situation`, `task`, `action`, and `result`, plus title and optional reflection. |
| Story state | `draft_needs_verification`, `verified`, or `retired`. |
| Field evidence | Per-field grounding status, matched proof IDs, and exact proof-summary quotes. |
| Coverage status | `covered` or `gap` for deterministic interview competency factors. |
| Freshness | `current` or `stale` with reasons about evidence currency. It does not delete or regenerate content. |

## How it works

`draft_interview_story` requires the four STAR fields and accepts optional `title`, `reflection`, tags, and profile-owned `proofPointIds`. Every new story starts as `draft_needs_verification`. The stored `fieldEvidence` evaluates title, situation, task, action, result, and reflection independently. A field is grounded only when its normalized content equals a complete owned proof summary. Substrings, fragments, paraphrases, and fabricated metrics are unverified and cite no unrelated proof. Supported fields retain the exact proof-summary quote with the matching proof ID.

`list_interview_stories` reads the profile’s stored stories. `interview_prep` can be profile-wide or tied to an owned job and application. It derives a deterministic question set, considers non-retired stories whose cited proofs are current, and reports factor coverage using only `covered` and `gap`. Its `gaps` list identifies factors without a usable story. It also writes a human-only debrief handoff message, not an interview record or an outcome.

`get_interview_prep` is a read-only restart readback. Each returned preparation record includes freshness computed from its underlying evidence. `current` means the relevant evidence remains current; `stale` includes reasons such as a retired story or historical proof. A stale record remains readable history: the tool does not remove it and does not automatically generate a replacement.

`interview_debrief_handoff` performs no write. It returns only the instruction that a human must confirm any debrief through the trusted local surface. MCP cannot verify a story, retire it, record a debrief, schedule an interview, or attest attendance. A human progresses a story from `draft_needs_verification` to `verified` with `story.verify`, or to `retired` with `story.retire`, through the exact id, revision, and content-hash binding described in [Authority](systems--authority).

## Integration points

- Story proof links depend on [Profile and proof](features--profile-and-proof).
- Job-specific questions draw from [Job intake](features--job-intake).
- Preparation can appear alongside materials and review work in [Pipeline and review](features--pipeline-and-review).
- The blocked-action catalog is in [Security](security).

## Entry points for modification

Change STAR validation, grounding, coverage, freshness readback, and handoff construction in `/home/pb_logani/projects/Jobsss plugins/jobsss/src/relationships.js`. Do not add an MCP verification or debrief mutation path. Human story transitions, stale-binding validation, and audit writes belong in `/home/pb_logani/projects/Jobsss plugins/jobsss/src/authority.js`.

## Key source files

| File | Role |
| --- | --- |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/src/relationships.js` | Story drafting, evidence, coverage, preparation, and debrief handoff. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/src/authority.js` | Trusted `story.verify` and `story.retire` decisions. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/skills/jobsss/references/human-only-handoffs.md` | Human-only interview and debrief boundaries. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/tests/jobsss-workflows.test.mjs` | Interview workflow coverage. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/tests/jobsss-closure-regressions.test.mjs` | Decision and restart regression coverage. |
