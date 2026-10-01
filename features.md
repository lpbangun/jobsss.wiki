# Features
Active contributors: Logani Bangun

## Purpose

JobSSS is a local job-search workspace for evidence-grounded preparation. The
core journey keeps intake, scoring, pipeline state, and review under the
host-provided `PLUGIN_DATA` directory. It does not claim that an application
was sent, submitted, approved, or completed.

## Key abstractions

| Name | File | One-line description |
| --- | --- | --- |
| Core journey | `skills/jobsss/references/standalone-journey.md` | Defines the offline path from diagnosis through human review. |
| MCP entry points | `src/mcp.js` | Validates JSON-RPC calls and dispatches the feature tools. |
| Domain handlers | `src/domain.js` | Coordinates profile, intake, scoring, lifecycle, and readback operations. |
| Local workflows | `src/workflows.js` | Records pipeline state, tasks, drafts, answers, and review artifacts. |
| Canonical store | `src/store.js` | Persists versioned records and derived projections under `PLUGIN_DATA`. |

## How it works

Run the core journey in this order:
`doctor` → `start` → `create_profile` → `import_job` → `list_jobs` →
`score_job` → `pursue_job` → `applications_plan` → `review_queue`.
`doctor` checks the bundled launcher and data directory. `start` initializes or
migrates durable state. A profile stores resume text, preferences, and proof
candidates. Job intake accepts inline or staged content. Scoring is local and
deterministic. Pursuit records a local readiness state and next actions.
Review remains a human decision boundary.

```mermaid
flowchart LR
    D[doctor] --> S[start]
    S --> P[profile]
    P --> I[intake]
    I --> F[fit score]
    F --> U[pursue]
    U --> L[pipeline]
    L --> R[review queue]
    R --> H[trusted human decision]
```

The extended workflows add secure URL and contact intake, saved searches,
discovery and saves, lifecycle tasks, application materials, reusable answers,
networking drafts, interview preparation, sync preview, and bounded
multi-job preparation. These operations remain local. External sending,
scheduling, browser application work, and authoritative approvals stay outside
the MCP surface.

| Workflow | Main tools | Summary |
| --- | --- | --- |
| Secure intake | `import_job`, `import_job_url`, `import_contact`, `list_contacts` | Read inline or staged job and contact data with path and URL controls. |
| Profile and preferences | `create_profile`, `list_profiles`, `update_profile`, `list_resumes`, `get_resume`, `add_proof_point` | Keep resume revisions, preferences, and evidence candidates profile-owned. |
| Discovery and saves | `create_saved_search`, `list_saved_searches`, `search_jobs`, `daily_discovery`, `save_job`, `skip_job`, `archive_job` | Find jobs from public or staged sources, then make explicit local decisions. |
| Scoring | `score_job`, `get_score` | Compute and read back deterministic fit and eligibility data. |
| Lifecycle and tasks | `pursue_job`, `applications_plan`, `update_application_status`, `list_tasks`, `update_task` | Track local readiness and next actions without attesting submission. |
| Materials | `inspect_resume_requirements`, `tailor_resume`, `draft_cover_letter`, `save_answer`, `list_answers`, `match_answers` | Draft proof-grounded materials and inspect coverage gaps. |
| Networking drafts | `record_research`, `map_reachable_network`, `plan_outreach`, `draft_outreach`, `list_outreach` | Prepare research, plans, and unsent outreach drafts. |
| Interview preparation | `draft_interview_story`, `interview_prep`, `get_interview_prep`, `interview_debrief_handoff` | Prepare stories and coverage notes for human review. |
| Batch preparation | `prepare_applications_batch`, `list_preparation_batches`, `record_contact_discovery` | Prepare several owned jobs in one bounded local request. |
| Sync preview | `preview_sync` | Inspect a secret-safe dry run without automatic or cloud sync. |

## Integration points

The host loads `skills/jobsss/SKILL.md` and calls the `jobsss` MCP server
through `./bin/jobsss mcp --data ${PLUGIN_DATA}`. `src/mcp.js` passes calls to
the domain layer, which uses `src/store.js` for atomic state and projections.
The trusted local CLI `./bin/jobsss decide` applies human decisions with the
authority rules in `src/authority.js`.

## Entry points for modification

Start with `skills/jobsss/SKILL.md` when changing user-facing routing or tool
guidance. Change `src/domain.js` for feature orchestration and `src/workflows.js`
for local lifecycle or material behavior. Update the matching tests before
changing a frozen contract.

## Key source files

| File | Role |
| --- | --- |
| `skills/jobsss/SKILL.md` | User-facing routes, boundaries, and workflow catalog. |
| `skills/jobsss/references/standalone-journey.md` | Tool order, argument expectations, and offline behavior. |
| `src/mcp.js` | MCP schemas, tool names, handlers, and error transport. |
| `src/domain.js` | Public domain operations and profile/job orchestration. |
| `src/workflows.js` | Pipeline, tasks, drafts, answers, and review helpers. |
| `src/discovery.js` | Job parsing, URL safety, saved-search adapters, and deduplication. |
| `src/store.js` | Schema migration, locking, atomic writes, and projections. |

## Related pages

- [Architecture](overview--architecture)
- [Getting started](overview--getting-started)
- [Profile and proof](features--profile-and-proof)
- [Job intake](features--job-intake)
- [Fit scoring](features--fit-scoring)
- [Application materials](features--application-materials)
- [Pipeline and review](features--pipeline-and-review)
- [Networking and outreach](features--networking-and-outreach)
- [Interview preparation](features--interview-preparation)
- [Batch preparation](features--batch-preparation)
- [Persistence](systems--persistence)
- [MCP server](systems--mcp-server)
- [Authority](systems--authority)
- [Security](security)
- [Data models](reference--data-models)
- [MCP tool reference](api--tool-reference)
