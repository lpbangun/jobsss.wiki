# Data models
Active contributors: Logani Bangun

## Purpose

Every durable JobSSS record lives in one canonical JSON document, `PLUGIN_DATA/store.json`, written only through the serialized commit transaction in `src/store.js`. This page is the entity reference for that store: the collections it holds, the fields each entity carries, how entities reference each other, the revision and evidence-freshness semantics that keep restarts honest, and the stable portable contracts that describe an application packet, a human decision outcome, and a bulk input drop without touching live state.

The store is the only source of truth. The projections under `PLUGIN_DATA` (aggregate JSON and workspace Markdown) are regenerated read-only views of it; editing a projection changes nothing. Shapes below are documented from the writing code — no fixture or user data is reproduced here, and raw resume text never leaves `store.json` (it is stripped from profile projections and list responses, and secret-shaped values are redacted on every write).

## Canonical store

`STORE_SCHEMA_VERSION` is 2 (`src/store.js`). A store carries `version` and `schemaVersion` markers (both 2), a monotonically increasing integer `revision` (always >= 1 after a commit), and an append-only `audit` array of events. A legacy v1 store migrates losslessly in memory — ids, fields, and records are kept, only markers and a `migration` audit entry are added — while a future schema above 2 is rejected (`unsupported_schema_version`) without rewriting anything.

| Collection key | Entities | Primary writer |
| --- | --- | --- |
| `profiles` | Candidate profiles | `src/domain.js` (`createProfile`, `updateProfile`, archive/restore) |
| `resumes` | Structured resume revisions | `src/domain.js` (`persistResumeRevision`) |
| `proofPoints` | Evidence claims needing human verification | `src/domain.js` (import, `addProofPoint`) |
| `jobs` | Postings: imported, discovered, saved, pursued | `src/domain.js` (import/pursue/lifecycle) |
| `scores` | Deterministic fit scores, keyed by `jobId` | `src/scoring.js` via `scoreJob` |
| `applications` | Local-only application records, keyed by `jobId` | `src/workflows.js` |
| `artifacts` | Review-queue drafts and readiness records | `src/workflows.js` (`buildMaterialDraft`) |
| `searches` | Profile-owned saved search definitions | `src/discovery.js` via `createSavedSearch` |
| `tasks` | Persistent local next actions | `src/workflows.js` (`syncTasksForApplication`) |
| `answers` | Reusable proof-grounded answer drafts | `src/workflows.js` (`addAnswer`) |
| `contacts` | Profile-owned people records | `src/relationships.js` (`importContact`) |
| `research` | People/company research notes | `src/relationships.js` (`recordResearch`) |
| `outreachPlans` | Unsent outreach plans | `src/relationships.js` (`planOutreach`) |
| `outreachDrafts` | Unsent outreach drafts | `src/relationships.js` (`draftOutreach`) |
| `interviewStories` | STAR story drafts with per-field grounding | `src/relationships.js` (`draftInterviewStory`) |
| `interviewPrep` | Interview preparation packets | `src/relationships.js` (`interviewPrep`) |
| `contactDiscoveries` | Bounded host-supplied contact evidence and misses | `src/composition.js` (`recordContactDiscovery`) |
| `preparationBatches` | One record per multi-job preparation batch | `src/composition.js` (`prepareApplicationsBatch`) |
| `decisions` | Human decision ledgers keyed by entity id | `src/authority.js` (trusted CLI only) |
| `audit` | Append-only event array on the store root | `src/store.js` (`appendAudit`) |

## Entity relationships

```mermaid
erDiagram
  profiles ||--o{ resumes : "currentResumeId / resumeRevisionIds"
  profiles ||--o{ proofPoints : "proofPointIds"
  profiles ||--o{ jobs : "profileId ownership"
  jobs ||--o| scores : "keyed by jobId"
  jobs ||--o| applications : "keyed by jobId"
  jobs ||--o{ artifacts : "jobId"
  jobs ||--o{ tasks : "jobId"
  jobs ||--o{ contactDiscoveries : "jobId"
  profiles ||--o{ answers : "proofPointIds grounding"
  contacts ||--o{ outreachPlans : "contactId"
  contacts ||--o{ outreachDrafts : "contactId"
  contactDiscoveries }o--o| contacts : "contactId join"
  contactDiscoveries }o--o| research : "researchId join"
  profiles ||--o{ interviewStories : "profileId"
  interviewStories ||--o{ proofPoints : "proofPointIds"
  profiles ||--o{ interviewPrep : "profileId"
  jobs ||--o{ interviewPrep : "jobId"
  profiles ||--o{ preparationBatches : "profileId"
```

Every job-scoped read and write enforces profile ownership (`profile_mismatch`); a discovery that was never saved or pursued stays database-only and materializes no job folder.

## Profile cluster

**profiles** — `id` (slug of the name, with a hash suffix when names collide), `name` plus `nameAliases` (renames keep prior names addressable), `preferences` (`targetRoleFamilies`, `industries`, `companyStages`, `locations`, `salary {min, max, currency}`, `dealbreakers`, `excludeRoles`, `skills`, `missionKeywords`, `values`, `workModel`, `communicationStyle`, `searchStrategy` — derived only from what the resume states, never from the candidate name), `resumeText` (raw text, canonical store only), `resumeIdentity`, `resume` (`identity {name, email}`, `sourceHash`, `verificationStatus: needs_verification`), `proofPointIds`, `resumeRevisionIds`, `currentResumeId`, and reversible `archivedAt`/`archiveReason`. Email or name collisions on import are reported (`ambiguous_profile`, `profile_conflict`), never silently merged.

**resumes** — `id` (`resume_<hash>`), `profileId`, per-profile positive integer `revision`, `sourceName`, `sourceHash` (SHA-256 of the resume text), `document` (`schemaVersion: 1`, identity, source hash, verification status), `verificationStatus`, `importedAt`. Revisions are append-only; re-importing identical content re-points `currentResumeId` at the existing record with an audit entry instead of minting a duplicate.

**proofPoints** — `id` (`proof_<hash>`), `profileId`, `summary`, `skills[]`, `metrics[]` (only numbers with units; bare years are dates, not metrics), `source` (`resume_import` or `inline`), `verification: human_required`, `status` (`needs_verification` or `retired` with `retiredAt`). Verification and retirement are human-only decisions recorded through the trusted CLI.

Active versus historical proof is one shared definition, `activeProofIdsForStore` (`src/store.js`): a resume-imported proof is eligible only while its id is in the current resume's proof set or its summary appears verbatim in the current resume text; independently added manual proof stays active unless retired. Historical proof remains stored with its provenance but contributes nothing to scoring, drafting, answer matching, or coverage.

## Job cluster

**jobs** — `id` (`job_<hash>`), `profileId`, parsed identity fields (`title`, `company`, `location`, `workModel`, `compensation`, `description`), `url`, `source` (`staged_file`/`inline_text`) and `sourceName`, `sourceHash` (SHA-256 of the posting text; identical re-import dedupes), `dedupeKey` (`company|title|location`), `saved`, `status`, lifecycle timestamps (`savedAt`, `skippedAt`, `archivedAt`, `pursuedAt`), `postingText` (verbatim), optional `applicationDetail` (Greenhouse board/detail provenance, normalized `questions[]` and `documents[]`, degraded markers), `detailCoverage`, `questionsStatus`, and composition duplicate markers (`duplicateOf`, `duplicateOfLogicalKey`, `localDuplicate`).

**scores** — keyed by `jobId`; contract `jobos.fit-score.v1` (`src/scoring.js`). Seven weighted dimensions: `roleFit` 28, `domainFit` 18, `seniority` 14, `locationWorkModel` 12, `compensation` 8, `missionInterest` 14, `networkAccess` 6. Each dimension carries `status` (`scored`/`unknown`/`contradicted`), `score`, `weight`, `reason`, and `evidenceRefs`. Top-level: `overall` (nullable), `baseOverall`, `scoreStatus` (`scored`/`review_required`/`insufficient_evidence`), `eligibility {status: excluded|unknown|eligible_for_review, actionable, hardFailures}`, `evidenceCoverage`, `confidence` (`high`/`medium`/`low`), `constraints[]` (dealbreakers, contradictions, compatibilities with candidate/posting evidence), `postingRisks[]`, `mode: deterministic-degraded`, `provider: null`. Unknowns stay `unknown`; eligibility fails closed.

**applications** — keyed by `jobId`: `status` from `APPLICATION_LOCAL_STATUSES` (`saved`, `researching`, `materials-ready`, `pursued`, `preparing`, `reviewing`, `withdrawn`, `archived`, `skipped`, `rejected`, `ghosted`, `offer-recorded`; new records start at `new`), `localOnly: true` always, stage timestamps (`savedAt`, `materialsReadyAt`, `pursuedAt`, `skippedAt`, `archivedAt`), human-observed outcome fields (`observedStatus`/`observedAt`/`observedBy`/`observationNote`), `history[]`, `outcomes[]`. Attestation statuses (`applied`, `submitted`, `sent`, `approved`, `attested`, `hired`, `accepted`, `offer-accepted`) are rejected outright (`external_status_forbidden`).

**artifacts** — `id` (`artifact_<hash>`), `jobId`, `profileId`, `kind` (`resume_draft`, `cover_letter_draft`, `application_readiness`, or free-form note kinds), `status` (`draft_needs_human_review`, plus human `approvedAt`/`rejectedAt` and `retired_<reason>` with `retiredAt`), `proofPointIds` (only proofs whose wording actually appears in the content), `contentHash`, `content`, `format` (`markdown`/`text`/`pdf`), resume-design grouping (`variantGroupId`, `designId`, `design`, `designSelection` — preference only, never an outcome), `export` (rendered PDF path, `sha256`, `pageCount`, `pageSize`, `engine`, `qa`), `resumeDocument` (canonical resume IR with its claim ledger), and coverage `gaps`. Regenerating identical content returns the existing record untouched, so a human approval is never overwritten or inherited by changed content.

**searches** — profile-owned saved search definitions (`id`, `profileId`, `name`, `adapter`, `config`, `minFit`) for public-ATS boards or staged offline fixtures. Run results are recorded as discovered jobs that stay database-only until explicitly saved or pursued.

**tasks** — `id` (`task_<hash>`), `profileId`, `jobId`, `text`, `kind` (`action`/`next`), `status` (`open`/`completed`/`cancelled` with `closedReason`). Deterministic ids make the persisted task set idempotent across restarts.

**answers** — `id` (`answer_<hash>`), `profileId`, `question`, `answer` (must be the exact stored proof wording, or omitted to compose from the cited proofs), `category`, `sensitivity` (`public`/`personal`/`sensitive`/`restricted`), `reuseScope` (`global`/`employer_specific`/`never_auto_fill`), `status: unverified`, `groundingStatus: proof_linked_needs_human_verification`, `proofPointIds` (at least one owned proof is mandatory). Readback adds `proofCurrency` (`active`/`historical`) from the shared active-proof definition.

## Network cluster

**contacts** — `id` (`contact_<hash>`), `profileId`, `name`, `role`, `company`, `email`, `emailAttribution`, `emailStatus` (`not_checked` or `provider_reported`; a provider-reported address is never a verified mailbox), `contactBrief` (attribution provenance parsed from `contact-brief.v1`), `source`/`sourceText`/`provenance`, `relationshipEvidence`, `notes`, `humanApproved: false`, `doNotUse: false`, `lastContactAt`, and `provenanceHistory[]` (bounded to 20 idempotent entries keyed by import event). Re-imports reconcile onto one logical contact by address or normalized name+company; human-approved, suppressed, human-noted, or decision-protected records are never collapsed.

**research** — `id`, `profileId`, nullable `jobId`, `company`, `subjectName`/`subjectCompany`, `findings[]`, `notes`, `source`.

**outreachPlans** — `id`, `jobId`, `profileId`, `contactId`, `goal` (`informational`/`referral`/`interview_prep`), reachability context (`pathType`, `channel`, `warmth`, `reachable`), `steps[]`, `status: draft_plan`, `delivered: false`. **outreachDrafts** add `kind` (`initial`/`follow_up`), `subject`, `body`, `proofPointIds`, `researchIds`, `internalNotes`, `status: draft_not_delivered`, `delivered: false`, `deliveredAt: null`. Nothing in either record is ever transmitted by the plugin.

**contactDiscoveries** — `id`, `schema: jobsss.contact-discovery/v1`, `profileId`, nullable `jobId`, `contactKey` (the stable `contact_<hash>` logical identity), `class` (`live`/`replay`/`fixture`; live requires current-run provider metadata), `status` (`contact_brief` with an attributed address, or `miss` with a `missReason {code, detail}` from a closed vocabulary), `subject {name, company, role}`, `provider {name, runId, retrievedAt}`, `evidence[]`, `humanProtected[]`, joins (`contactId`, `researchId`), and `history[]`. A miss is non-fatal bounded preparation and never blocks the packet.

## Interview cluster

**interviewStories** — `id`, `profileId`, `state` (`draft_needs_verification`/`verified`/`retired`), the six content fields (`title`, `situation`, `task`, `action`, `result`, `reflection`), `competencyTags[]`, `audienceTags[]`, `proofPointIds[]`, per-field `fieldEvidence` (a field is `grounded` only when its normalized text exactly equals an owned proof summary) and `fieldProvenance`, `grounded`, `groundingStatus`, `revision`, `changeKind`. Verification and retirement are human-only. **interviewPrep** — `id`, `profileId`, nullable `jobId`/`applicationId`, derived `questions[]`, story-factor `coverage[]` (`covered`/`gap`) over active stories, `gaps[]`, `storyIds[]`, `actions[]`, and a `debriefHandoff` that is human-only; the plugin never records or attests an interview outcome.

## Composition cluster

**preparationBatches** — `id` (`batch_<hash>`), `schema: jobsss.preparation-batch/v1`, `profileId`, `class`, `requestedJobIds[]`, per-item results with statuses from `prepared`/`partial`/`failed`/`blocked`/`duplicate`/`skipped`, `duplicates[]`, `skipped[]`, aggregate `summary` (with `externalActions: 0`), batch `status`, `runs` counter, and `boundaries {localPreparationOnly, externalActions: 0, sent: false, submitted: false, applied: false, providerNeutral}`. Bounded to 5 jobs and 8 contacts per job. **decisions** — keyed by entity id: a ledger with `profileId` and `history[]` entries (`action`, `revision`, `actor`, `note`, `createdAt`). Only the trusted CLI writes here; MCP can list pending handoffs but never completes a decision.

## Revision and freshness semantics

Three revision layers never stand in for each other. **Store revision**: each commit bumps the integer `revision`; callers pass `expectedRevision` and a mismatch rejects with `stale_revision` before anything persists, and rejected writes leave state untouched. **Resume revision**: per-profile content revisions are append-only with a `currentResumeId` pointer. **Portable packet/job revision**: the positive integer in `packet.schema.json` identifies the portable format snapshot and is explicitly not MCP authority. Human decisions bind to an exact `id` + `revision` + `contentHash` (lowercase SHA-256) together; a portable outcome additionally requires `actor: trusted_local`.

Derived freshness is readback-only and never persisted or hashed into decisions: `evidenceFreshnessForStore` (`src/store.js`) marks an artifact or prep record `stale` or `current` based on whether every cited proof and story is active and unretired, and answer readback reports `proofCurrency`. A packet whose `readiness` is `ready` while required asks are missing is rejected as `fabricated_readiness` — missing stays missing.

## Stable portable contracts

Defined in `contracts/` with JSON schemas, validated offline by `src/p3-contracts.js` (no MCP wiring, no store writes, no authority). All use stable lowercase error codes, lowercase SHA-256 hashes, and portable posix-style relative paths.

| Contract | Format | Key rules |
| --- | --- | --- |
| Packet | `jobsss.packet/v1` | `jobId` + positive `revision` + `contentHash` (SHA-256 of the stable key-ordered serialization over `format, jobId, revision, components, asks, answers, checklist`); `components` (`resumePdf`, `coverLetter`, `answers`, `checklist`) are portable relative paths or `null`; answers must link to real ask ids; incomplete is a valid state; send/submit/apply attestation fields are rejected (`remote_attestation`). |
| Outcome | trusted CLI decision record | `action` must be one of the 12 trusted decision actions (`proof.verify`, `artifact.approve`, `artifact.reject`, `contact.approve`, `contact.suppress`, `story.verify`, `story.retire`, `debrief.record`, `debrief.correct`, `outreach.sent`, `outreach.outcome`, `application.observe_status`); `actor` must be `trusted_local`; MCP-shaped payloads (`tool`/`expectedRevision`) are rejected. Validators check shape only — they grant no authority and never check live staleness. |
| Bulk input | JSONL drop | One record per line with `provenance: host_provided` and posting `text` and/or a public http/https `url`; hard limits fail the drop (100 records, 1,048,576 bytes, 100,000 chars per record), per-record errors use stable codes; per-text SHA-256 dedup keeps one copy; `stagedPath` must be a portable relative path; secret-looking fields and absolute paths are rejected. |

## Key source files

| Path | Why it matters |
| --- | --- |
| `src/store.js` | Schema version, collections, active-proof definition, freshness, atomic commits. |
| `src/domain.js` | Profiles, resumes, proof extraction, jobs, Greenhouse detail, searches, lifecycle. |
| `src/workflows.js` | Applications, artifacts, tasks, answers, application status vocabulary. |
| `src/relationships.js` | Contacts, research, outreach, interview stories and prep, contact brief parsing. |
| `src/composition.js` | Contact discoveries, preparation batches, evidence classes, miss codes. |
| `src/scoring.js` | Fit contract, dimension weights, eligibility and score status semantics. |
| `src/p3-contracts.js` | Portable contract validators and stable error codes. |
| `contracts/packet.schema.json`, `contracts/outcome.schema.json`, `contracts/bulk-input.schema.json` | The cross-language schema descriptions of the portable shapes. |

## Related pages

- [Configuration](reference--configuration)
- [Dependencies](reference--dependencies)
- [Persistence](systems--persistence)
- [Contracts](systems--contracts)
- [Authority](systems--authority)
- [Fit scoring](features--fit-scoring)
