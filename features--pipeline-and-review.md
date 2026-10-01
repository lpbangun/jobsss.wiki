# Pipeline and review
Active contributors: Logani Bangun

## Purpose

The pipeline records local preparation for one profile-owned job. It makes next work and draft review visible without claiming an application, message, approval, or other outside action occurred. Human decisions leave the MCP path and use the trusted local CLI described in [Authority](systems--authority).

## Key abstractions

| Abstraction | Meaning |
| --- | --- |
| `pursue_job` | Records local pursuit, marks the job saved, creates readiness tasks, and creates an `application_readiness` review artifact. |
| `applications_plan` | Read-only readiness view with score, blockers, coverage, and actionable next steps. |
| `APPLICATION_LOCAL_STATUSES` | The allowed local lifecycle: `saved`, `researching`, `materials-ready`, `pursued`, `preparing`, `reviewing`, `withdrawn`, `archived`, `skipped`, `rejected`, `ghosted`, and `offer-recorded`. |
| Review artifact | A local draft or readiness record that needs human review; it is not an approval. |
| Decision handoff | A persistent MCP-created request marker. It grants no authority and completes nothing. |

## How it works

`pursue_job` first checks that the job belongs to the named profile. It records `pursued` locally, keeps the job and application lifecycle fields aligned, creates deterministic profile-owned tasks, and adds an `application_readiness` artifact with a verification checklist. It does not submit, send, or contact anyone.

`applications_plan` combines the stored application, fit score, open tasks, and any linked application-detail questions or documents. It reports `needs_score`, `ready_for_review`, `excluded`, or `closed` readiness. Skipped, archived, withdrawn, rejected, and ghosted applications are terminal locally: their open tasks are cancelled and the plan returns no next actions. The related job record stays as local history.

`update_application_status` accepts only the local statuses in `APPLICATION_LOCAL_STATUSES`. It rejects attesting values such as `applied`, `submitted`, `sent`, `approved`, `hired`, and `accepted` with `external_status_forbidden`; unsupported values fail with `invalid_status`. A terminal update cancels open application tasks and retires active artifacts for that job. `list_tasks` reads all persistent tasks for a profile, while `update_task` changes an owned task only between `open` and `completed`. `syncTasksForApplication` maintains the deterministic task set when the lifecycle changes.

`review_queue` returns non-retired draft artifacts plus a review fallback for active jobs that have a score or application record. Linked application details add unanswered required questions and documents to the queue. `preview_sync` and `preview_export` produce local, secret-redacted previews. They exclude raw resume text, redact credential-like environment values, and transmit nothing.

MCP can use `list_decision_handoffs` to inspect pending decision items and `create_decision_handoff` to save a human-review marker. Neither function approves a record or changes external state. A human must list the exact binding and run `./bin/jobsss decide --data <dir> --action <action> --id <id> --revision <n> --content-hash <sha256>`; stale bindings fail without a write.

## Integration points

- Job ownership and score data come from [Job intake](features--job-intake) and [Fit scoring](features--fit-scoring).
- Resume and cover-letter artifacts enter this queue through [Application materials](features--application-materials).
- Local state and regenerated tracker views are documented in [Persistence](systems--persistence).
- Trusted completion rules are in [Authority](systems--authority).

## Entry points for modification

Change lifecycle values, task synchronization, previews, and review-artifact behavior in `/home/pb_logani/projects/Jobsss plugins/jobsss/src/workflows.js`. Keep the domain wrappers in `/home/pb_logani/projects/Jobsss plugins/jobsss/src/domain.js` thin and preserve profile ownership checks. Changes to handoff semantics or CLI bindings belong in `/home/pb_logani/projects/Jobsss plugins/jobsss/src/authority.js`, not in an MCP tool.

## Key source files

| File | Role |
| --- | --- |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/src/workflows.js` | Lifecycle writes, task synchronization, review artifacts, and secret-safe previews. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/src/domain.js` | MCP-facing pursuit, planning, status, task, and review-queue handlers. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/src/authority.js` | Pending decisions, non-authoritative handoffs, and trusted CLI completion. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/tests/jobsss-workflows.test.mjs` | Workflow behavior coverage. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/tests/jobsss-journey.test.mjs` | End-to-end local journey coverage. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/tests/jobsss-closure-regressions.test.mjs` | Restart and human-decision regression coverage. |
