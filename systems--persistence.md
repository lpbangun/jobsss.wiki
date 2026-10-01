# Persistence
Active contributors: Logani Bangun

## Purpose

JobSSS keeps all durable workspace state below the host-provided `PLUGIN_DATA` directory. `src/store.js` owns the canonical `store.json` and coordinates its derived JSON and Markdown views so local review files follow committed state.

The canonical store is authoritative. Projections are regenerated read-only mirrors; editing one does not change the store. See [Architecture](overview--architecture) for the data-directory map and [Data models](reference--data-models) for entity shapes.

## Directory and key abstractions

| Path or abstraction | Role |
| --- | --- |
| `PLUGIN_DATA/store.json` | Canonical schema-versioned JSON state. |
| `PLUGIN_DATA/jobsss.lock` | Exclusive per-data-directory mutation lock. |
| `PLUGIN_DATA/projections/*.json` | Aggregate review mirrors plus `audit.md`. |
| `PLUGIN_DATA/jobs/<jobId>/job.json` | Indexed projection for an explicitly acted-on job. |
| `PLUGIN_DATA/applications/<jobId>/application.json` | Indexed local application projection. |
| `PLUGIN_DATA/profiles/<profileId>/profile.md` | Generated profile workspace document. |
| `PLUGIN_DATA/profiles/<profileId>/tracker.md` | Generated local application tracker. |
| `PLUGIN_DATA/applications/<jobId>/application.md` | Generated application preparation packet. |
| `PLUGIN_DATA/applications/<jobId>/contacts/<contactKey>.md` | Generated contact evidence or miss record. |
| `src/store.js` | Canonical state, locking, migration, transaction, and redaction. |
| `src/projection.js` | Pure deterministic Markdown projection builders. |

## How it works

```mermaid
flowchart LR
  M[Mutation] --> L[Acquire jobsss.lock]
  L --> R[Check expectedRevision]
  R --> W[Stage atomic temp files]
  W --> C[Rename projections and store.json]
  C --> P[Regenerated projections]
```

`STORE_SCHEMA_VERSION` is 2. `ensureDataDir` creates and resolves the data directory but rejects the installed plugin root or any path within it. `storeSchemaVersionOnDisk` reads the on-disk marker without changing state. `loadStore` normalizes legacy v1 state in memory; a subsequent `commitStore` or `saveStore` persists the schema-2 markers and an audit migration entry. Existing records, fields, and IDs remain intact. Future schema versions are rejected without rewriting canonical bytes.

`commitStore(dataDir, { expectedRevision }, mutate)` is the mutation boundary. It acquires `jobsss.lock` with exclusive creation. A live PID in that file produces `store_locked`; a dead holder is removed and retried. It then loads the current store and rejects a non-matching `expectedRevision` as `stale_revision` before calling `mutate`, so a stale update persists nothing. `saveStore` routes a caller-supplied snapshot through the same transaction and defaults its expected revision to the snapshot revision when available.

The transaction validates projection paths, stages writes beside their targets, and renames them atomically. `writeFileAtomic` is the small temp-plus-rename primitive. The larger commit transaction writes aggregate projections, indexed projections, workspace Markdown, and finally `store.json`, which is the logical commit point. It rolls back renamed files on exceptions and removes temporary or backup files. It does not claim cross-file atomicity after a hard process kill.

`buildAggregateProjectionWrites` regenerates `projections/state.json`, `profiles.json`, `proof-points.json`, `jobs.json`, `applications.json`, `review.json`, `searches.json`, `tasks.json`, `contacts.json`, `network.json`, and `interviews.json`, plus `projections/audit.md`. `deriveProjectionTargets` handles indexed job and application files, including job posting and application-detail files when the stored job qualifies. It does not create a job folder for an untracked discovery.

`redactSecrets` removes secret-shaped environment values, `sk-` tokens, and private-key blocks from canonical and derived outputs. `safeProfile` also excludes raw `resumeText` from profile projections. Shared helpers include `slug`, `id`, `now`, `tokenize`, `hashText`, `dedupeKeyForJob`, `activeProofIdsForStore`, and `evidenceFreshnessForStore`.

## Integration points

`src/projection.js` exports `WORKSPACE_PROJECTION_SCHEMA` as `jobsss.workspace-projection/v1` and has no filesystem, network, subprocess, or clock access. Its `workspaceProjectionWrites` function builds descriptors consumed by the store transaction. `profileMarkdown`, `trackerMarkdown`, `applicationMarkdown`, and `contactMarkdown` render reviewable files deterministically. `portableDocumentPath` returns a safe portable filename, `contactArtifactKey` gives a stable logical contact key, and `fitRationaleLines` renders only stored fit information.

The Markdown renderers preserve recorded human-only state; they never synthesize approval, verification, sending, submission, or observed external outcomes. `audit.md` is a human- and agent-readable trail built from the canonical audit entries.

## Entry points for modification

Add persistent fields through the store transaction and preserve old records during normalization. If a field must be locally reviewable, add it to an aggregate or workspace projection builder instead of writing an independent file. Keep writes under `PLUGIN_DATA`, preserve revision checks, and use the existing confinement validation for every new projection path.

## Key source files

| Path | Why it matters |
| --- | --- |
| `src/store.js` | Store schema, migration, locking, commits, projections, and redaction. |
| `src/projection.js` | Pure workspace projection definitions. |
| `tests/jobsss-persistence.test.mjs` | Migration, lock, stale-write, and redaction coverage. |
| `tests/consistency-regression.test.mjs` | Consistency and restart regression coverage. |
| `tests/jobsss-journey.test.mjs` | Persisted workflow and restart behavior. |
| `tests/jobsss-integrity.test.mjs` | Projection confinement and atomic-write checks. |

## Related pages

- [Architecture](overview--architecture)
- [Data models](reference--data-models)
- [Security](security)
- [Authority](systems--authority)
