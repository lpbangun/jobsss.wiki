# Networking and outreach
Active contributors: Logani Bangun

## Purpose

Networking records profile-owned contact evidence, research, and unsent outreach drafts. It does not discover people, verify mailboxes, send messages, infer permission, or make a referral claim. The host may supply contact evidence, but a person remains subject to human review.

## Key abstractions

| Abstraction | Meaning |
| --- | --- |
| `contact-brief.v1` | A native JSON contact-brief input with subject and optionally attributed provider-reported address information. |
| Logical contact | A profile-scoped person identity reconciled by address or normalized name and company when safe. |
| Reachability path | `cold_professional_contact`, `weak_acquaintance`, or `channel_pending`; a local planning signal, not permission to message. |
| Outreach goal | `informational`, `referral`, or `interview_prep`. |
| Outreach draft | Recipient-facing `subject` and `body`, separate `internalNotes`, and always `delivered: false` at creation. |

## How it works

`import_contact` accepts a plain contact card or text, an inline `contact-brief.v1` JSON document, or a regular staged file below `PLUGIN_DATA`. It rejects arbitrary paths. Native brief parsing retains the subject, role when supplied, evidence URLs, lookup metadata, address attribution, and mailbox status. New records are always `humanApproved: false`; a brief address is `provider_reported`, and no address is presented as a verified mailbox. A profile URL is not a messaging channel.

Re-imports are conservative. The same address returns the existing logical contact. An address-less import can reconcile to a single machine-created address-bearing record for the same normalized name and company. An address-bearing import can fill one safe address-less machine record, including legacy duplicates; the surviving record keeps reconciliation provenance and source metadata. Same-name people at different companies are distinct. Human-approved, suppressed, `doNotUse`, human-noted, decision-ledger-protected, and conflicting-address records are never collapsed or overwritten.

`list_contacts` returns the profile collection. `record_research` saves person or company notes and findings, optionally tied to an owned job; `list_research` reads them back. `map_reachable_network` joins contacts and matching research for an owned job. It distinguishes a supplied cold professional email path, weak acquaintance evidence, and stakeholders with a channel still pending. That map is local network-access evidence for fit work; it never establishes deliverability, consent, or a referral.

`plan_outreach` selects or validates a same-company contact, writes steps and internal constraints, and stays a `draft_plan`. `draft_outreach` creates an initial or follow-up draft. Its subject and body are recipient copy, while internal notes preserve the unsent boundary and channel caveats. Both plans and drafts support only `informational`, `referral`, and `interview_prep` goals. `list_outreach` returns plans, drafts, and follow-ups. All generated drafts have `delivered: false`; human confirmation of an actual send uses the trusted decision route.

## Integration points

- Host-supplied people results can be recorded through [Batch preparation](features--batch-preparation).
- Reachability feeds the network-access evidence used by [Fit scoring](features--fit-scoring).
- Outreach drafts can cite profile proof from [Profile and proof](features--profile-and-proof).
- Human approval, suppression, and send observation follow [Authority](systems--authority).

## Entry points for modification

Modify parsing, reconciliation, research, reachability, and outreach records in `/home/pb_logani/projects/Jobsss plugins/jobsss/src/relationships.js`. Preserve the narrow staged-path check and the protected-contact rules when changing reconciliation. Keep tool registration and domain re-exports aligned in `/home/pb_logani/projects/Jobsss plugins/jobsss/src/domain.js`.

## Key source files

| File | Role |
| --- | --- |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/src/relationships.js` | Contact parsing, reconciliation, research, reachability, plans, and drafts. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/src/domain.js` | Networking tool exports. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/skills/jobsss/SKILL.md` | Networking routing and safety contract. |
| `/home/pb_logani/projects/Jobsss plugins/jobsss/tests/contact-brief-import-regression.test.mjs` | Native brief and reconciliation regression coverage. |
