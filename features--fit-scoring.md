# Fit scoring
Active contributors: Logani Bangun

## Purpose

Fit scoring produces a deterministic local assessment of one profile and one owned job. It explains each dimension with evidence references and a reason, and it fails closed when supplied facts cannot establish eligibility.

`score_job` writes a score to durable state. `get_score` is a read-only restart readback of the stored score, eligibility, constraints, and dimensions.

## Key abstractions

| Name | File | One-line |
| --- | --- | --- |
| Fit contract | `src/scoring.js` | The frozen `jobos.fit-score.v1` response shape. |
| Dimension | `src/scoring.js` | A weighted, evidence-backed scored or unknown aspect of fit. |
| Constraint | `src/scoring.js` | A confirmed, cleared, or unresolved eligibility gate or contradiction. |
| Compensation parser | `src/compensation.js` | A local parser for stated currency, range, interval, and base-pay status. |
| Stored score | `src/domain.js` | The profile/job score persisted under the job ID. |
| Reachability map | `src/relationships.js` | Local contact and research paths for a job; it never sends outreach. |

## How it works

```mermaid
flowchart LR
  A[Owned profile and active proof] --> C[Deterministic proposal]
  B[Owned job] --> C
  C --> D[Dimensions and constraints]
  D --> E[Eligibility and score status]
  E --> F[store.scores by job ID]
  F --> G[get_score readback]
```

`score_job` in `src/domain.js` requires that the job belongs to the profile. It selects proof tied to the current resume plus independent non-retired manual proof. It calls `localScore` in `src/scoring.js` and persists the result in `store.scores[jobId]`. `get_score` reloads it after restart, rejects another profile's job, and reports no score until scoring has run.

The result contract is `jobos.fit-score.v1`, in `deterministic-degraded` mode with `provider: null`. It always includes these weights, which total 100:

| Dimension | Weight | Evidence basis |
| --- | ---: | --- |
| `roleFit` | 28 | Resume, active proof, candidate role signals, posting title, and requirements. |
| `domainFit` | 18 | Candidate domain language and the full posting. |
| `seniority` | 14 | Candidate target and resume evidence against stated role-level language. |
| `missionInterest` | 14 | Candidate mission or values and posting description. |
| `locationWorkModel` | 12 | Stated locations, work model, office requirements, and related constraints. |
| `compensation` | 8 | Candidate floor and directly stated comparable posting pay. |
| `networkAccess` | 6 | Local network-path evidence when a completed people-research input exists. |

Every dimension carries its weight, a human-readable reason, and deduplicated evidence references. Missing evidence yields `status: "unknown"` and `score: null`; it does not become a speculative numeric value. The weighted overall is calculated only when role fit and seniority are known and known dimensions carry at least 70 total weight. Otherwise the overall is null with `insufficient_evidence`.

Constraints make disqualifying facts visible. The scorer identifies remote-only versus required office attendance, a guaranteed-base floor shortfall, work-authorization conflicts, missing required technology, excluded seniority, insufficient experience, excessive travel, and incompatible night work. A confirmed dealbreaker makes `overall` zero, `scoreStatus` `review_required`, `eligibility.status` `excluded`, and `eligibility.actionable` false. A confirmed contradiction also requires review. Unknown gates prevent an actionable recommendation. An excluded role is never an actionable high-fit recommendation.

`parseCompensation` in `src/compensation.js` isolates salary-bearing clauses, prefers explicit base-salary labels, parses supported currencies and ranges, and preserves interval and base-pay status. A comparable floor requires a positive candidate minimum, matching currency, a parsed range, no non-base-only statement, and annual or unknown interval. It never invents an exchange rate. Bonus, equity, OTE, and total-compensation-only language do not satisfy a guaranteed-base floor; hourly pay is not compared to an annual floor. Missing, unparseable, or currency-mismatched pay stays unknown rather than implying eligibility.

The local reachability surface is `mapReachableNetwork` in `src/relationships.js`. It maps profile-owned, non-suppressed contacts and relevant research to the job company, marks whether a supplied email is reachable, and makes no claim about permission, deliverability, referral, or sending. The current standalone scorer deliberately reports `networkAccess` as unknown because it has no completed people-research run input. Use the map as the evidence source for human review and follow the [Networking and outreach](features--networking-and-outreach) workflow; do not represent a mapped path as a score boost without that completed evidence contract.

## Integration points

MCP registrations in `src/mcp.js` expose `score_job` and `get_score`. Score results feed local pipeline planning in `src/domain.js`; excluded fits produce no next actions. The score is profile- and job-owned state, described in [Persistence](systems--persistence) and [MCP server](systems--mcp-server).

The compensation regressions in `tests/scoring-pay-regression.test.mjs` verify matching-currency ranges, unknown missing or mismatched pay, no bonus/equity substitution, deterministic output, and stored readback. See [Job intake](features--job-intake) and [Pipeline and review](features--pipeline-and-review).

## Entry points for modification

Treat the dimensions, weights, status semantics, and eligibility rules in `src/scoring.js` as a contract. A scoring change must retain evidence references, preserve unknown for absent facts, and add regression coverage for the affected gate. Keep compensation parsing separate in `src/compensation.js`; do not convert ambiguous compensation into a numeric floor.

## Key source files

| File | Responsibility |
| --- | --- |
| `src/scoring.js` | Contract, dimensions, constraints, eligibility, and weighted finalization. |
| `src/compensation.js` | Conservative local compensation parsing. |
| `src/domain.js` | Score persistence and read-only score retrieval. |
| `src/relationships.js` | Local reachable-network mapping. |
| `src/mcp.js` | Scoring and network MCP tool registration. |
| `tests/scoring-pay-regression.test.mjs` | Compensation and readback regressions. |
| `tests/jobsss-workflows.test.mjs` | End-to-end MCP workflow coverage. |
| `README.md` | Product-level scoring rules and weights. |
