# MCP tool reference
Active contributors: Logani Bangun

## Purpose

This page lists all 61 tools the bundled `jobsss` server advertises on `tools/list`, grouped by the workflow they serve. Every name, description, and input schema is declared literally in `src/mcp.js`; nothing here is inferred from the skill text. Each tool prepares, drafts, plans, records, or reads local state under `PLUGIN_DATA`. None sends, submits, applies, approves, or attests an external action.

```mermaid
flowchart LR
  A[Profiles and proof] --> B[Job intake]
  B --> C[Discovery and saved searches]
  C --> D[Scoring and pipeline]
  D --> E[Application materials]
  D --> F[Networking and outreach]
  E --> G[Interview preparation]
  H[Sync preview and decision handoffs] -.->|humans only| I[./bin/jobsss decide]
  J[Host composition] --> D
  J --> E
  J --> F
```

## Directory and key abstractions

| Path or abstraction | Role |
| --- | --- |
| `src/mcp.js` | Single source of truth: `TOOLS` (61 entries) and the frozen `HANDLERS` map. |
| `src/domain.js` | Profile, resume, job, scoring, pipeline, materials, and task handlers. |
| `src/workflows.js` | Pipeline, materials, answers, and sync-preview implementations called by `src/domain.js`. |
| `src/relationships.js` | Contacts, research, network mapping, outreach drafts, and interview preparation. |
| `src/composition.js` | `prepare_applications_batch`, `record_contact_discovery`, and their readback tools. |
| `src/authority.js` | `list_decision_handoffs` and `create_decision_handoff`; the completion surface is the CLI. |
| `src/discovery.js` | Saved-search execution and public ATS adapters behind `search_jobs` and `daily_discovery`. |
| `src/resume-browser.js` | `list_resume_designs`, `doctor.resumeRenderer`, and the local Chrome/Edge PDF path. |

## Tool groups

Group counts sum to 61. Purposes are condensed from the descriptions in `src/mcp.js`.

### Runtime and durable state — 2

| Tool | Purpose |
| --- | --- |
| `doctor` | Diagnose the bundled runtime and the isolated `PLUGIN_DATA`; JobOS is not required. |
| `start` | Initialize or migrate versioned durable state under `PLUGIN_DATA`. |

### Profiles and proof — 6

| Tool | Purpose |
| --- | --- |
| `create_profile` | Create a profile, or reimport into an explicit `profileId` or its former name. Resume email collisions are reported as `identityCollisionProfileIds`; no other profile is overwritten. |
| `list_profiles` | Read one profile-owned profile without raw resume text; archived profiles require `includeArchived: true`. |
| `update_profile` | Update local preferences, or correct the current resume identity with `resumeIdentity.name` and/or `resumeIdentity.email`. |
| `archive_profile` | Reversibly archive one explicit profile; requires the current integer `expectedRevision` and records an audit entry. |
| `restore_profile` | Restore one previously archived profile; requires the current integer `expectedRevision` and records an audit entry. |
| `add_proof_point` | Add a structured proof candidate that requires human verification. |

### Resume revisions and design previews — 8

| Tool | Purpose |
| --- | --- |
| `list_resumes` | List structured resume revisions and verification state for a profile. |
| `get_resume` | Read the full current resume text and identity; a read-only restart readback. |
| `inspect_resume_requirements` | Read exact archived job requirements with source lines and required/preferred/contextual priority before tailoring. |
| `inspect_resume_qa` | Read renderer, page, layout, and review-gate status for one profile-owned resume draft. |
| `list_resume_designs` | List the available resume PDF designs. Selecting a design records a preference only. |
| `compare_resume_designs` | Render the same canonical resume content in every available design as reviewable PDF variants, sharing one content hash. No design is declared a winner. |
| `list_resume_design_variants` | Read generated design variants and the recorded local preference for one content revision. |
| `select_resume_design` | Record a local preference for one rendered resume design; it does not attest submission or record an application outcome. |

### Job intake — 3

| Tool | Purpose |
| --- | --- |
| `import_job` | Import job text inline or from an allowed staged file under `PLUGIN_DATA`; deduplicates content. |
| `import_job_url` | Fetch and parse a public http/https job URL for local review; rejects `file:` and private URLs. |
| `list_jobs` | List profile-owned imported and discovered jobs. |

### Discovery and saved searches — 4

| Tool | Purpose |
| --- | --- |
| `create_saved_search` | Create a profile-owned public-ATS saved search using a board token or a staged offline fixture. |
| `list_saved_searches` | List profile-owned saved searches. |
| `search_jobs` | Run one saved search and retain discoveries database-only. |
| `daily_discovery` | Run all of a profile's public-ATS or staged searches; discoveries stay database-only until saved or pursued. |

### Scoring and pipeline — 10

| Tool | Purpose |
| --- | --- |
| `score_job` | Compute the JobOS-compatible seven-dimension deterministic offline fit. |
| `get_score` | Read the stored score for an owned job; a read-only readback of fit, eligibility, and constraints. |
| `save_job` | Save a job locally and create next-action state; performs no external action. |
| `skip_job` | Skip a job locally. |
| `archive_job` | Archive a job locally. |
| `pursue_job` | Record local pursuit and readiness tasks; never performs an external action. |
| `applications_plan` | Read local pipeline readiness and next actions. |
| `update_application_status` | Update local-only lifecycle state; authoritative external states are blocked. |
| `list_tasks` | List persistent profile-owned tasks and next actions. |
| `update_task` | Update a local task as open or completed. |

### Application materials — 8

| Tool | Purpose |
| --- | --- |
| `tailor_resume` | Create a source-linked canonical resume draft. `style` selects navy, editorial, or scan; `format: "pdf"` requires local Chrome or Edge and exports a searchable Letter PDF under `PLUGIN_DATA`. |
| `revise_resume` | Create a new source-backed draft by suppressing or preferring explicit claim IDs from the inspectable ledger; preserves prior drafts and never accepts free-form unsupported claims. |
| `render_resume` | Regenerate and render a canonical resume draft through local Chrome/Edge, then return PDF QA; there is no native resume fallback. |
| `draft_cover_letter` | Create a short supported cover letter with separate review metadata; `format: "pdf"` exports native PDF bytes under `PLUGIN_DATA`. |
| `save_answer` | Generate or store a reusable answer from exact selected proof summaries; never auto-fills or sends. |
| `list_answers` | List profile-owned reusable answer drafts. |
| `match_answers` | Match stored answer drafts to questions for human review. |
| `review_queue` | List profile-owned draft artifacts and review items. |

### Networking and outreach — 8

| Tool | Purpose |
| --- | --- |
| `import_contact` | Import an inline or `PLUGIN_DATA`-staged contact record, including the documented `contact-brief.v1` JSON; arbitrary paths are rejected. The record stays `humanApproved: false`. |
| `list_contacts` | List profile-owned contacts. |
| `record_research` | Record local people or company research notes. |
| `list_research` | List profile-owned people and company research notes. |
| `map_reachable_network` | Map local profile-owned contact paths to a job; never contacts anyone. |
| `plan_outreach` | Persist a local outreach plan; never transmits. |
| `draft_outreach` | Persist a local initial or follow-up outreach draft; never transmits. |
| `list_outreach` | List local outreach plans and drafts. |

### Interview preparation — 5

| Tool | Purpose |
| --- | --- |
| `draft_interview_story` | Persist a STAR story draft that needs human verification. |
| `list_interview_stories` | List profile-owned interview story drafts. |
| `interview_prep` | Persist interview questions, story coverage, gaps, and a human debrief handoff. |
| `get_interview_prep` | Read persisted interview preparation. |
| `interview_debrief_handoff` | Return the trusted human-only debrief handoff without attesting an outcome. |

### Sync preview and decision handoffs — 3

| Tool | Purpose |
| --- | --- |
| `preview_sync` | Return a secret-safe local sync/export preview; transmits nothing. |
| `list_decision_handoffs` | List pending non-authoritative decision handoffs for a profile. Completion requires the trusted local CLI `./bin/jobsss decide`; MCP never completes or forges a human decision. |
| `create_decision_handoff` | Create a non-authoritative local handoff marker for human review. Grants no authority and never completes a human decision. |

### Host composition — 4

| Tool | Purpose |
| --- | --- |
| `prepare_applications_batch` | Prepare up to five owned jobs for one profile in one bounded local request: score, pursue, tailor materials, record host-supplied people evidence, and persist tracker and next actions. Per-item failures are isolated and a contact miss is non-fatal. |
| `record_contact_discovery` | Record one bounded contact-discovery outcome: attributed contact evidence or an honest structured miss with a reason code. Never searches, sends, or invents an address. |
| `list_preparation_batches` | Read back recorded local preparation batches and their per-item statuses from `PLUGIN_DATA`. |
| `list_contact_discoveries` | Read back recorded local contact evidence and misses for a profile, optionally for one job. |

## Aliases and shared handlers

The dispatch map is explicit about names that share an implementation.

| Advertised name | Handler in `src/mcp.js` |
| --- | --- |
| `revise_resume` | `domain.tailorResume` — the same handler as `tailor_resume`, distinguished by the `excludeClaimIds`/`preferClaimIds` inputs. |
| `render_resume` | `(dataDir, args) => domain.tailorResume(dataDir, { ...args, format: "pdf" })` — `tailor_resume` with `format` forced to `pdf`. |
| `save_answer` | `domain.saveAnswer`. |
| `list_answers` | `domain.answersList` — the advertised name differs from the domain export name. |

## Not available on MCP

The frozen human-only catalog and the blocked application-form triple (`submit_application_form`, `inspect_application_form`, `assist_application_form`) are absent from `TOOLS` and `HANDLERS`. Calling one returns protocol error `-32602`; it is never listed and never claims a completion. The catalog and the handoff procedure are documented in `skills/jobsss/references/human-only-handoffs.md` and routed by `skills/jobsss/SKILL.md`.

## Integration points

The skill in `skills/jobsss/SKILL.md` routes the core journey (`doctor`, `start`, `create_profile`, `import_job`, `list_jobs`, `score_job`, `pursue_job`, `applications_plan`, `review_queue`) and the extended local workflows by tool name, so any change to a name or required input is a skill-visible contract change. `tests/jobsss-mcp-compat.test.mjs` asserts the required journey names are present and the blocked names are absent; `tests/jobsss-integrity.test.mjs` and `tests/jobsss-composition.test.mjs` cover tool behavior end to end.

## Entry points for modification

Edit the `TOOLS` array and the `HANDLERS` map in `src/mcp.js` together. Keep the schema as strict as the handler's real contract — the required keys and enums are the only arguments a caller can rely on. Handlers live in `src/domain.js`, `src/workflows.js`, `src/relationships.js`, `src/composition.js`, or `src/authority.js` depending on the group table above.

## Key source files

| Path | Why it matters |
| --- | --- |
| `src/mcp.js` | Declares every tool name, description, schema, and handler binding. |
| `src/domain.js` | Handler implementations for most groups. |
| `src/workflows.js` | Pipeline, materials, answers, and sync preview. |
| `src/relationships.js` | Contacts, research, outreach, and interview preparation. |
| `src/composition.js` | Host-composition tools and their bounds. |
| `src/authority.js` | Decision handoff tools and the trusted CLI. |
| `skills/jobsss/SKILL.md` | Intent-to-tool routing that depends on these names. |

## Related pages

- [MCP protocol](api)
- [MCP server](systems--mcp-server)
- [Human authority](systems--authority)
- [Security](security)
- [Application materials](features--application-materials)
- [Batch preparation](features--batch-preparation)
