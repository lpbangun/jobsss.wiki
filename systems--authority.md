# Authority

Active contributors: Logani Bangun

## Purpose

Human authority is the one capability that never travels through MCP. `src/authority.js` defines a closed catalog of trusted decision actions, derives the pending decision list from the store, and applies each decision only through the trusted local CLI `./bin/jobsss decide`, bound to the exact entity `id`, `revision`, and `contentHash`. MCP can mark that a human should decide something; it can never decide, forge, or attest anything.

## Key abstractions

| Abstraction | Path |
| --- | --- |
| Trusted action catalog, pending list, `decide`, handoffs | `src/authority.js` |
| `runCli` dispatch that routes `decide` | `src/cli.js` |
| Atomic commits, hashing, redaction, freshness | `src/store.js` |
| The two MCP handoff tools on the 61-tool surface | `src/mcp.js` |
| Frozen human-only handoff catalog (skill side) | `skills/jobsss/references/human-only-handoffs.md` |
| 22 human-only domain names | `tests/helpers/jobsss-gate0.mjs` |
| 25 blocked names and 5 unsupported names | `tests/helpers/jobsss-live-mcp.mjs` |
| Authority gates B36–B40 | `tests/jobsss-authority.test.mjs` |

## The action catalog

`TRUSTED_DECISION_ACTIONS` in `src/authority.js` holds exactly 13 names, grouped per entity type by the frozen `ACTIONS_BY_TYPE` map:

- `proof.verify`
- `artifact.review_visual`, `artifact.approve`, `artifact.reject`
- `contact.approve`, `contact.suppress`
- `story.verify`, `story.retire`
- `debrief.record`, `debrief.correct`
- `outreach.sent`, `outreach.outcome`
- `application.observe_status`

The README cites the count twice and disagrees with itself: "12 decision actions" in the authority table, "Thirteen actions exist" in the CLI section. The code is the truth: 13 names, because `artifact.review_visual` was added with first-class resume rendering. The portable outcome contract (`src/p3-contracts.js` and `contracts/outcome.schema.json`) still carries the earlier 12-name list; [Contracts](systems--contracts) covers that mirror and its drift.

## Pending decisions

`pendingDecisionItems` derives the queue read-only from the store, with no writes. For each pending proof, artifact, contact, story, debrief, outreach draft, or application it emits the exact binding a human needs: `id`, `kind`/`action`, `type`, `revision`, `contentHash`, `title`, `allowedActions`, and a note naming the CLI. Artifact, story, and debrief items also carry computed `freshness`. Retired or `retired_*` artifacts stay in history but leave the queue. `listPendingDecisions` wraps that derivation for `decide --list`.

Revisions live in a per-entity decision ledger (`store.decisions[<entityId>].revision`), so completing one decision never invalidates the items listed beside it. The content hash is recomputed from the entity's canonical authored content (`canonicalPayload`) on every list and every decide. Mutable decision state — verification flags, approvals, delivery, outcomes, observations — is excluded from the canonical payload, so a follow-on decision on the same entity (debrief record then correct, outreach sent then outcome) keeps a stable hash while the revision advances.

## How it works

```mermaid
sequenceDiagram
    participant Host as Agent host
    participant Mcp as src/mcp.js (61 tools)
    participant Store as PLUGIN_DATA / src/store.js
    participant Human as Human via ./bin/jobsss decide

    Host->>Mcp: tools/call create_decision_handoff
    Mcp->>Store: marker record (actor agent_requested_human_review)
    Store-->>Host: handoff id; no authority granted
    Human->>Store: decide --list (items with exact id, revision, contentHash)
    Human->>Store: decide --action A --id E --revision N --content-hash H
    Store->>Store: recompute canonical hash and ledger revision
    alt stale or mismatched binding
        Store-->>Human: typed conflict (stale_revision / content_hash_mismatch), nothing persisted
    else exact binding
        Store->>Store: apply effect, bump revision, audit actor trusted_local
        Store-->>Human: ok result; message states no external action
    end
```

`applyHumanDecision` rejects first, persists second. Shape errors fail typed: `missing_binding`, `unknown_decision_action`, `invalid_revision`, `invalid_content_hash`. The action must belong to the entity type (`decision_action_incompatible`); resume drafts carry extra gates (`resume_qa_incomplete`, `resume_visual_review_required`, `resume_evidence_ownership`, `resume_proof_unverified`, `decision_already_complete`). A snapshot pre-check runs `validateBinding` before any write, so a stale binding persists nothing. The decision then commits inside `commitStore`, where the binding is re-validated under the exclusive lock, so a concurrent trusted decision on the same entity rejects as stale instead of overwriting (B38).

On success the effect is applied, the ledger revision is bumped, and `store.audit` records a `human_decision` entry with `actor: 'trusted_local'`. Attribution is the point: an externally observed application status recorded through `application.observe_status` is a human observation attributed to the human, never to JobSSS. Every action's success message states that no external action was performed — JobSSS never claims it sent, submitted, applied, approved, or interviewed on anyone's behalf.

## The CLI surface

`runCli` in `src/cli.js` routes `decide` to `decideCommand`, with `decidePrintHelp` behind `decide --help`. The surface is:

```bash
./bin/jobsss decide --data <dir> --list
./bin/jobsss decide --data <dir> --action <action> --id <id> \
  --revision <n> --content-hash <sha256> [--note <text>] [--outcome <v>] [--status <v>]
```

`--data` defaults to `PLUGIN_DATA`. A bare `decide`, or one without `--action` and `--id`, lists pending items; otherwise all four binding flags are required. Output is JSON passed through `redactSecrets`, so secrets never leak through decide stdout. Failures print `{ok:false,error:{code,message}}` and exit 1.

## Handoffs over MCP

MCP exposes exactly two authority-adjacent tools, `list_decision_handoffs` and `create_decision_handoff`, defined in `src/mcp.js`. `createDecisionHandoff` in `src/authority.js` writes a marker record with `actor: 'agent_requested_human_review'`, a `kind` constrained to `[a-z0-9._-]{1,64}`, and an audit `decision_handoff_created` entry; `expectedRevision` participates in the atomic write contract, so a stale revision rejects before any persistent change. Approval or authority arguments are ignored; the marker grants nothing and completes nothing. Gate B39 proves it: with `JOBSSS_AUTHORITY=human` and forged `approved`/`authority`/`actor` flags, proofs stay unverified, artifacts stay unapproved, and every forgery-shaped tool call rejects as blocked.

## The blocked catalog

`BLOCKED_MCP_TOOLS` in `tests/helpers/jobsss-live-mcp.mjs` freezes 25 names that must never appear on `tools/list`: the 22 `HUMAN_ONLY_DOMAIN_TOOLS` names from `tests/helpers/jobsss-gate0.mjs` (`approve_artifact`, `attest_application_submitted`, `mark_outreach_sent`, `record_interview_debrief`, and 18 more) plus `submit_application_form`, `inspect_application_form`, and `assist_application_form`. A separate `UNSUPPORTED_MCP_TOOLS` list freezes five more names: `apply_job`, `send_email`, `send_outreach`, `schedule_interview`, `browser_apply`. `skills/jobsss/references/human-only-handoffs.md` documents the same names on the skill side. The absence and documentation are audited by B23 in `tests/jobsss-workflows.test.mjs`, the compat gates in `tests/jobsss-mcp-compat.test.mjs`, B36 and B39 in `tests/jobsss-authority.test.mjs` (including the 12-name `AUTHORITY_FORGERY_TOOLS` list), and the skill-corpus check B7 in `tests/jobsss-gate0.test.mjs`.

## Integration points

`decide` reads and writes the same store as MCP: same `loadStore`, same `commitStore` lock, same redaction (see [Persistence](systems--persistence) and [Data models](reference--data-models)). Boundary 5 in [Architecture](overview--architecture) names this split and [Security](security) covers the trust boundary it creates. Feature pages consume the outcomes: [Pipeline and review](features--pipeline-and-review) for handoff markers and artifact decisions, [Interview preparation](features--interview-preparation) for `story.verify`, and [Networking and outreach](features--networking-and-outreach) for `outreach.sent`.

## Entry points for modification

To add an action, extend `TRUSTED_DECISION_ACTIONS` and `ACTIONS_BY_TYPE` in `src/authority.js`, add the effect in `applyDecisionEffect`, the message in `decisionMessage`, and the binding logic in `validateBinding` and `pendingKindFor`. Then update the frozen lists in `tests/helpers/jobsss-productization.mjs` and the blocked catalog in the test helpers so the gates keep pace. Changed action semantics will re-run B36–B40 in `tests/jobsss-authority.test.mjs`.

## Key source files

| File | Role |
| --- | --- |
| `src/authority.js` | `TRUSTED_DECISION_ACTIONS`, `ACTIONS_BY_TYPE`, `canonicalPayload`, `pendingDecisionItems`, `listPendingDecisions`, `applyHumanDecision`, `validateBinding`, `listDecisionHandoffs`, `createDecisionHandoff`, `decideCommand`, `decidePrintHelp` |
| `src/cli.js` | `runCli` dispatch for `decide` and `--help` routing |
| `src/store.js` | `commitStore` (locked re-validation), `hashText`, `redactSecrets`, `evidenceFreshnessForStore` |
| `src/mcp.js` | `list_decision_handoffs` and `create_decision_handoff` tool definitions |
| `skills/jobsss/references/human-only-handoffs.md` | frozen human-only catalog on the skill side |
| `tests/jobsss-authority.test.mjs` | B36–B40: surface exclusivity, exact binding, stale conflicts, forgery denial, audit agreement |

Related pages: [Contracts](systems--contracts), [Architecture](overview--architecture), [Security](security), [MCP server](systems--mcp-server), [Persistence](systems--persistence), [Pipeline and review](features--pipeline-and-review).
