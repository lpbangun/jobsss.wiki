# Batch preparation
Active contributors: Logani Bangun

## Purpose

Batch preparation makes one bounded local request prepare owned jobs for one profile. It composes the ordinary workflow tools instead of creating a separate workflow, records truthful per-item results, and never searches for people, sends mail, submits an application, or fabricates work to meet a count.

## Key abstractions

| Abstraction | Meaning |
| --- | --- |
| `jobsss.preparation-batch/v1` | The durable batch-record schema. |
| Batch bound | At most five jobs and at most eight supplied contacts per job. |
| Item status | `prepared`, `partial`, `failed`, `blocked`, `duplicate`, or `skipped`. |
| Evidence class | Required host evidence label: `live`, `replay`, or `fixture`. |
| Contact outcome | Either `contact_brief` with an attributed provider-reported address or `miss` with a structured reason. |

## How it works

`prepare_applications_batch` selects explicit tracked jobs, ranks them by stored score, and plans no more than five. Closed local jobs and hard exclusions are skipped. Jobs with the same employer, title, and location logical key are marked duplicate rather than receiving a second packet. Each pending item runs the individual-tool sequence: score, pursue, tailor a resume, draft a cover letter when justified, record supplied people evidence, create an unsent outreach plan and draft only when a reachable supplied channel exists, then collect review gaps and next actions.

```mermaid
flowchart LR
  S[Stored owned jobs] --> F[Score and pursue locally]
  F --> M[Tailor materials]
  M --> C[Record host-supplied contact or miss]
  C --> O[Create unsent outreach draft when reachable]
  O --> P[Write packet and tracker projections]
```

An item can be `partial` when score evidence is unknown or no profile proof matches an extracted requirement. It is `blocked` for ownership or missing-proof failures, `failed` for other item errors, and still does not stop the remaining items. Re-running the same request reuses durable jobs, artifacts, contacts, research, and unsent drafts rather than duplicating them. The sequence is intended to produce the same durable state as running the individual tools in order.

`record_contact_discovery` records one bounded host outcome. `contact_brief` requires an address and provider attribution; its address remains `provider_reported`, never a verified mailbox. A `miss` is non-fatal and must use one of: `no_public_channel`, `not_found`, `identity_mismatch`, `uncertain`, `not_enriched`, `no_candidates`, `budget_exhausted`, `provider_error`, `timeout`, `rate_limited`, or `replay_no_match`. Both outcomes join the local research surface; a brief may also join a local unapproved contact.

Evidence class is mandatory. `live` needs a provider plus either a current run ID or capture time. `replay` must name its original run. `fixture` remains explicitly labelled. An unattributed address is refused. `list_preparation_batches` and `list_contact_discoveries` are read-only restart readbacks.

Every commit regenerates deterministic workspace views, including `profiles/<id>/tracker.md`, `applications/<jobId>/application.md`, and `applications/<jobId>/contacts/<contactKey>.md`. Regeneration preserves human-only contact protection, artifact approval, and recorded outcome state.

## Integration points

- Input jobs, scoring, and materials use [Job intake](features--job-intake), [Fit scoring](features--fit-scoring), and [Application materials](features--application-materials).
- Contact evidence uses [Networking and outreach](features--networking-and-outreach).
- Projection semantics are documented in [Persistence](systems--persistence).
- The host-facing tool inventory is in [MCP tool reference](api--tool-reference).

## Entry points for modification

Change planning bounds, item execution, evidence validation, and batch readbacks in `/home/pb_logani/projects/Jobsss plugins/jobsss/src/composition.js`. Preserve composition through the public domain and relationship functions rather than duplicating their behavior. Modify projection descriptors and the protected-state-preserving rendering rules in `/home/pb_logani/projects/Jobsss plugins/jobsss/src/projection.js`.

## Key source files

| File | Role |
| --- | --- |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/src/composition.js` | Batch planning, per-item composition, contact discovery, and readbacks. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/src/projection.js` | Deterministic tracker, packet, and contact-evidence projections. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/skills/jobsss/SKILL.md` | Host-composition routing and local-only contract. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/tests/consistency-regression.test.mjs` | Composition equivalence and projection regression coverage. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/tests/quality-captured-mcp.test.mjs` | Captured MCP quality coverage. |
