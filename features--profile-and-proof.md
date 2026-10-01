# Profile and proof
Active contributors: Logani Bangun

## Purpose

Profiles keep a candidate identity, resume revisions, preferences, and
resume-derived evidence together under one profile id. Resume claims are
human-verified candidates, not automatic facts. The profile path preserves
prior evidence when a later import changes the resume.

## Key abstractions

| Name | File | One-line description |
| --- | --- | --- |
| Profile intake | `src/domain.js` | `createProfile` reads inline resume text or an allowed staged file. |
| Resume identity | `src/domain.js` | `resumeDocument` detects name and email, while `resumeIdentity` overrides corrections. |
| Proof candidate | `src/domain.js` | `extractProofPoints` records summaries, skills, metrics, and human-required status. |
| Resume revision | `src/domain.js` | `persistResumeRevision` stores content-hashed structured revisions and the current pointer. |
| Profile preferences | `src/domain.js` | `defaultPreferences` derives role families and skills from resume sections unless explicit values are supplied. |
| Durable state | `src/store.js` | `commitStore` guards mutations with revisions and writes projections. |

## How it works

`create_profile` accepts `name` plus inline `resumeText`, `text`, or
`content`, or a file path staged under `PLUGIN_DATA`. Arbitrary paths are
rejected by the intake boundary. The first profile stores the original text,
detects resume identity, derives preferences from stated role and skills
sections, and extracts proof candidates. A repeated import can target an
existing profile by `profileId`, exact name, or a former name alias.

If the incoming resume email matches another profile, the result reports
`identityCollisionProfileIds`. The existing profile is not overwritten. A
name collision is handled with a distinct profile id or a typed conflict when
the name and email point to different profile histories. Use `update_profile`
with `resumeIdentity.name` or `resumeIdentity.email` to correct extracted
identity. The correction updates the current readback and audit trail without
creating a new resume content revision.

```mermaid
flowchart TD
    R[Resume text or staged file] --> C[create_profile]
    C --> I[Identity and preferences]
    C --> V[Proof candidates]
    C --> Q[Structured resume revision]
    I --> U[update_profile]
    V --> H[Human verification handoff]
    Q --> L[list_resumes / get_resume]
```

Each proof has `verification: human_required` and
`status: needs_verification` when extracted or added with `add_proof_point`.
An identical proof retry compares canonical profile, summary, skills, metrics,
and source content. It returns the existing record, keeping its id,
verification state, and history. A changed summary, skills, or metrics creates
a separate unverified record, so prior evidence remains available as history.
Current matching uses active proof only; historical or retired proof stays
stored but does not contribute to scoring or tailored material.

`list_resumes` returns revisions in order with the current marker.
`get_resume` reads back the current resume text, structured document, identity,
and verification status after a restart. `update_profile.preferences` accepts
target role families, skills, compensation floor, locations, work model,
mission keywords, and related preference fields. A real preference revision,
such as a new target role family, is used by tailored output; formatting-only
changes do not create a different source claim.

`archive_profile` and `restore_profile` are reversible mutations. Both require
the current integer `expectedRevision`. Archive records `profile_archived` in
the audit log and blocks normal profile use until restore. Restore records
`profile_restored` and leaves jobs, resumes, and proof records in place.

## Integration points

The MCP schemas and handlers are declared in `src/mcp.js`. Profile mutations
use `src/store.js` for revision checks, locks, audit entries, and projections.
Tailoring and scoring consume active profile proof through `src/workflows.js`
and the shared store eligibility helper. Human verification uses the trusted
local `./bin/jobsss decide` path described in
`skills/jobsss/references/human-only-handoffs.md`.

## Entry points for modification

Start in `src/domain.js` at `createProfile`, `updateProfile`, `addProofPoint`,
`archiveProfile`, and `restoreProfile`. Change proof extraction or preference
derivation beside those functions, then check the profile regression tests.
Use `src/workflows.js` when the change affects how active proof reaches scores,
answers, or drafted materials.

## Key source files

| File | Role |
| --- | --- |
| `src/domain.js` | Profile creation, identity correction, proof extraction, revisions, and archive lifecycle. |
| `src/workflows.js` | Active-proof selection for scoring, coverage, and material drafts. |
| `src/store.js` | Active-proof eligibility, canonical persistence, audit, and revision guards. |
| `src/mcp.js` | Profile tool schemas and dispatch handlers. |
| `tests/jobsss-profile-recovery.test.mjs` | Identity collision, correction, revision, and archive/restore coverage. |
| `tests/profile-proofs-regression.test.mjs` | Resume-derived preferences, bullet extraction, and metric preservation. |
| `tests/contact-brief-import-regression.test.mjs` | Related staged-intake path and profile setup behavior. |
| `skills/jobsss/references/standalone-journey.md` | Profile workflow contract and human-only boundary. |

## Related pages

- [Features](features)
- [Getting started](overview--getting-started)
- [Architecture](overview--architecture)
- [Application materials](features--application-materials)
- [Fit scoring](features--fit-scoring)
- [Persistence](systems--persistence)
- [Authority](systems--authority)
- [Data models](reference--data-models)
- [MCP tool reference](api--tool-reference)
