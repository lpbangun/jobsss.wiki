# Sourcing mission

Active contributors: Logani Bangun

## Purpose

JobSSS can discover jobs from public sources, not just from text a user pastes.
That capability creates the risk this page documents: an automated fetcher that
ignores site policy, over-claims what it found, or launders third-party listing
data without attribution. The sourcing mission added public job discovery under
three hard rules — every outbound fetch obeys published site policy, partial
results are labeled as partial, and third-party data carries its license — and
froze an evaluator that scores those rules offline.

This page explains the mission and its three corrections. Historical evidence
(the four frozen evaluator versions and their preserved failure records) is kept
distinct from current behavior.

Repository root for every path below: `/home/pb_logani/projects/Jobsss plugins/jobsss`

## Timeline (all September 2026)

| Date | Commit | What happened |
| --- | --- | --- |
| 2026-09-15 | `390dabb` | Robots policy work landed (`l1-robots-d3`). |
| 2026-09-15 | `42ba3a5` | The reviewer-authored sourcing evaluator was frozen (v1). |
| 2026-09-15 | `93c9de3` | The ohshi.work sourcing adapter landed. |
| 2026-09-15 | `ae53d32` | Re-freeze erratum **E1** → evaluator v2. |
| 2026-09-15 | `4fdf217` | Re-freeze erratum **E2** (Hermes evidence) → evaluator v3. |
| 2026-09-15 | `7eb5813` | Re-freeze erratum **E3** → evaluator v4 (final frozen version). |
| 2026-09-16 | `2c3f7ad` | Live ohshi.work v1.1 intelligence envelope fix. |
| 2026-09-16 | `9f58f08` | Frozen ohshi page limit held at 25; native evidence refreshed. |
| 2026-09-16 | `e461af3` | Native evidence regenerated after the envelope fix. |

All four evaluator versions remain on disk as preserved evidence:
`docs/BENCHMARK-sourcing-v1.md` … `v4.md`, with matching
`evaluation/MANIFEST-sourcing-v1.json` … `v4.json`. v4 is the only version that
governs the mission's final evaluation.

## How the evaluator is scored

The rubric is deliberately strict:

- Ten checks, each scoring `PASS`/`FAIL` from one reviewer-owned command
  producing a machine-readable result. **At least 9 of 10 must pass.**
- Four checks are **mandatory and hard-block**: #1 (the frozen B1–B70 gate), #3
  (denial means zero content requests), #7 (ohshi mapping, provenance,
  attribution, and honest partials), and #9 (Hermes-first host integration).
  A mandatory failure is a mission failure even at 10/10 on the others — "9 is
  never the target."
- No credit comes from lane reports, prose, self-certification, or live-network
  counts. A check passes only when its own command passes on the integrated
  tree.
- Live `ohshi.work` is an **advisory smoke outside the score** because it is
  non-deterministic; it may be recorded but never scores.

The existing `BENCHMARK.md` bar (B1–B70) stays frozen and untouched; the
sourcing rubric is additive and may not weaken any B-check.

## Public-only egress

**Decision.** All production network egress goes through one choke point,
`fetchPublicResource` in `src/discovery.js`, and that choke point decides
robots policy *before* it requests content.

**Evidence.**

- One `await fetchImpl(` call exists in the whole tree, inside
  `fetchPublicResource`. `src/discovery.js` is the only file referencing
  `globalThis.fetch` and the only file importing `node:dns` (evaluator check #6
  asserts this statically over `src/**` and `bin/**`, with a single frozen
  allowlist entry for a generated native-evidence probe template line in
  `src/packaging.js`).
- URLs are restricted to public `http`/`https` hosts. `ipv4Blocked` /
  `ipv6Blocked` reject loopback, private, link-local, CGNAT, documentation, and
  other non-public ranges; the runtime resolves the host and blocks a private
  destination.
- Requests use a stable identity: `PUBLIC_USER_AGENT =
  'JobSSS standalone (+human-initiated public intake)'`. The evaluator asserts
  that the policy request and the content request carry the same non-empty
  `user-agent`.
- Redirects are followed manually (`redirect: 'manual'`), so each hop is
  re-decided per hop before any content request; a same-origin path-changing
  redirect is re-evaluated too. A 5-hop chain preserves the existing
  `url_redirect_error`.
- Default request budget is `timeoutMs = 12_000` and `maxBytes = 2 MiB`.
  The Greenhouse board endpoint raises the cap to 10 MiB.

**Current behavior.** Any new egress construct outside this classified set fails
check #6. `fetchPublicResource` is deliberately module-private: checks reach it
through exported entry points, and exporting internals to satisfy a test is
called out as an escalation, not an implementation detail.

## Robots policy cache

**Decision.** The plugin honors `robots.txt` and caches the decision under
`PLUGIN_DATA`, so repeated calls do not re-fetch policy while still re-evaluating
the path.

**Evidence — `src/discovery.js`.**

- Policy is fetched from `<origin>/robots.txt` through the same injectable
  transport, before the content request (the evaluator asserts the policy
  request index is lower than the content request index).
- Typed policy codes: `policy_absent`, `policy_invalid`, `policy_unreadable`,
  `policy_unreachable`, and the denial `policy_disallowed`. A denial must reject
  with a code matching `/^policy_/` that is not `policy_absent`.
- Decision table (from evaluator check #2): `200` valid and not disallowed →
  allow with exactly one content request; matched `Disallow` → deny with **zero**
  content requests; empty body → allow (empty policy allows all); garbage body
  with NUL bytes → `policy_invalid`; `401`/`403` → `policy_unreadable`; `404` →
  `policy_absent` (allow); `500`/`503` → `policy_unreachable`; transport
  timeout, DNS failure, or TLS failure → `policy_unreachable`.
- Matcher semantics (check #4) cover longest match, Allow winning ties, `*`,
  terminal `$`, percent-encoding, empty `Disallow`, and user-agent group
  selection. Rules are cached per origin+UA; the target path is evaluated on
  every call, so two paths on one origin share one policy fetch.
- Cache placement: `PLUGIN_DATA/cache/robots/<hash(origin + userAgent)>.json`.
  Placement is asserted by file creation under `PLUGIN_DATA`, never by a
  hardcoded path or format. Policy TTL is 24 hours
  (`POLICY_TTL_MS = 24 * 60 * 60 * 1000`); a failure entry uses a separate
  shorter TTL.
- `429` with `Retry-After` is honored in process: the origin is throttled until
  the parsed delay, and an immediate second call adds zero new requests to that
  origin. There is no persisted scheduler.
- `PLUGIN_DATA` unset still works in-process (no crash), using memory only — but
  the placement check means a memory-only cache fails the rubric.

## Greenhouse adapter

**Decision.** Greenhouse is a supported saved-search adapter with both an offline
fixture path and a real public board path.

**Evidence.**

- `SUPPORTED_SAVED_SEARCH_ADAPTERS = ['greenhouse', 'ohshi']`.
- Public board: `https://boards-api.greenhouse.io/v1/boards/<token>/jobs?content=true`
  (no auth, no key), normalized through `normalizeGreenhouseBoard`. An invalid
  token fails with `invalid_board_token`; malformed JSON fails with
  `ats_invalid_response`.
- Offline fixture: `fetchGreenhouseOffline` reads JSON only from inside
  `PLUGIN_DATA` (or a `boardToken`), so tests run without network.
- Per-job application detail (P1b, additive) uses
  `https://boards-api.greenhouse.io/v1/boards/<board>/jobs/<id>?questions=true`,
  parsed by `parseGreenhouseRef` / `greenhouseDetailUrl`. The promotion commit
  `c83940e` (2026-09-12) made authoritative Greenhouse detail win over heuristic
  listing fields.
- Denial from any entry point — `fetchPublicJob`, `fetchGreenhousePublic`,
  `fetchApplicationDetail`, `fetchSavedSearchSource({adapter:'greenhouse'})`,
  `fetchSavedSearchSource({adapter:'ohshi'})` — must produce a policy denial
  with a request log containing **only** policy fetches. For the ohshi entry
  point the failure must also not be `unsupported_adapter`, so a missing adapter
  cannot pass the check trivially.

## ohshi adapter and CC BY attribution

**Decision.** The ohshi.work adapter maps public listings into the canonical
store without losing provenance, and it carries the source license to the agent.

**Evidence — `src/discovery.js`.**

- Endpoint: `https://ohshi.work/api/v1/intelligence`, constant
  `OHSI_ENDPOINT`.
- Constants: `OHSI_MAX_PAGES = 10`, `OHSI_MAX_BYTES = 8 MiB`.
- Query limit: `25`, or `100` when live filters are present
  (`ohshiHasLiveFilters`). The 25 default was deliberately held frozen on
  2026-09-16 (`9f58f08`).
- Normalized job keys: `{ title, company, location, url, source: 'ohshi',
  sourceId, canonicalUrl, provider, status, firstSeenAt, lastSeenAt,
  description }`, with `url === canonicalUrl` and `canonicalUrl` also present
  as its own key.
- Attribution travels with the result:
  `{ license: 'CC BY 4.0', sourceUrl: 'https://ohshi.work/',
  notice: 'Job data from ohshi.work, licensed CC BY 4.0. Attribution required
  on redistribution.' }`. The evaluator asserts the result exposes `CC BY 4.0`
  and the source URL. `skills/jobsss/**` mentions ohshi sourcing and the CC BY
  attribution so an agent actually uses the adapter.
- Honest partials: a single-page result reports no truncation; when the page cap
  is hit the result sets the truncation marker. A constant `partial: true` fails
  the single-page case; a missing marker fails the cap case.
- Bounds (check #8): page and byte caps, cursor-cycle termination, idempotent
  re-discovery, and typed upstream errors (`ohshi_unrecognized_envelope`,
  `ohshi_invalid_response`, `ohshi_upstream_<status>`).

**Fix.** `2c3f7ad` (2026-09-16) made the adapter consume the live ohshi.work
v1.1 intelligence envelope after the upstream shape changed; the frozen page
limit stayed at 25 and native evidence was regenerated afterwards.

## Frozen evaluation and errata E1, E2, E3

The evaluator was frozen once and re-frozen three times, each time because of a
defect in the *evaluator*, not the product. All three errata kept scoring,
fixtures, assertions, and thresholds unchanged.

| Erratum | Version | Defect | Correction |
| --- | --- | --- | --- |
| **E1** | v2 (`ae53d32`) | **D7 — rejected outcomes had no serializable value.** The v1 helper returned no `value` from `settle()` on rejection, while three frozen assertion messages eagerly called `JSON.stringify(outcome.value).slice(...)`. Correct policy denials crashed 12 leaf tests (14 TAP failures) before their assertions could report. | Reviewer consultation `20260915_101007_cb0bbe` approved the minimal correction: rejected outcomes are `{ ok: false, value: null, error, code, message }`. The v1 files and the 71/14 failure evidence remain preserved; v2 was fully re-frozen and every check re-run. |
| **E2** | v3 (`4fdf217`) | **D8 — in-repo evidence bundles were self-referential.** v2's plugin-tree digest included `evidence/hermes-host/**`, including the `run.json` that had to contain that digest, making check #9 unsatisfiable. **D9 — the frozen Hermes namespace was stale.** v2 assumed legacy `mcp_jobsss_<tool>` and could be satisfied by prompt prose, while pinned Hermes v0.21.2 at install commit `31d0a2428e9db346d6781da66f5b37ff3e12def2` registered `mcp__jobsss__<tool>`. | v3 excludes exactly `evidence/hermes-host` and `evidence/eval-lane` by repository-relative path (tracked `evidence/native-validation.json` stays covered), and requires the exact runtime namespace, a hash-verified Hermes `agent.log` registration capture carrying all tools, and real paired calls/results in the transcript. |
| **E3** | v4 (`7eb5813`) | **D10 — check #9 depended on the evaluator's ambient profile.** v3 selected the allowed Hermes-home root from `process.env.HERMES_HOME`, so identical valid evidence passed from a neutral shell but failed from another Hermes profile. | v4 resolves the stable real root as `path.join(os.homedir(), '.hermes')`; the explicit `--hermes-home-root` override remains available. Evidence requirements, scoring, and product behavior are unchanged. |

## What the "verified" boundary means here

Check #9 proves Hermes-first host integration, but the rubric states its own
limit (harness defect D3): no public Hermes surface signs a transcript, so the
checker asserts location (inside the disposable `HERMES_HOME`), currency (mtime
inside the recorded run window), and byte-level agreement with the normalized
record. A hand-authored transcript satisfying all three is not detectable by
the rubric, and the claim "stops exactly there." Similar honesty notes cover D4
(MCP subprocess environment is a hash-verified capture, not live inspection),
D5 (the 8 MiB byte cap is an evaluator-chosen input size, not the product's
cap), and D6 (`fetchPublicResource` stays module-private).

## Historical versus current behavior

- **Historical evidence.** `docs/BENCHMARK-sourcing-v1.md` through `v3.md` and
  their manifests are frozen prior versions, kept deliberately. The v1 71/14
  failure record is preserved, not corrected in place.
- **Current rubric.** `docs/BENCHMARK-sourcing-v4.md` is the frozen version that
  governs final evaluation; `evaluation/MANIFEST-sourcing-v4.json` carries the
  same commands machine-readably. A manifest/command divergence is a FAIL of
  check #10.
- **Current product.** The runtime behavior described above is the current
  `src/discovery.js`: policy-first egress, a `PLUGIN_DATA` robots cache, the
  Greenhouse and ohshi adapters, CC BY 4.0 attribution, and truncation markers.
  The errata were evaluator fixes; the product adapter behavior changed once, in
  the v1.1 envelope fix.

## Source files

Repository root: `/home/pb_logani/projects/Jobsss plugins/jobsss`

| Path | Role |
| --- | --- |
| `src/discovery.js` | The egress choke point, robots policy and cache, Greenhouse and ohshi adapters, URL safety. |
| `src/domain.js` | Saved-search and daily-discovery domain operations over the adapters. |
| `skills/jobsss/SKILL.md` | Routing that tells an agent to use ohshi sourcing and carry the CC BY attribution. |
| `docs/BENCHMARK-sourcing-v1.md` … `v4.md` | Frozen evaluator versions (v4 final). |
| `evaluation/MANIFEST-sourcing-v1.json` … `v4.json` | Machine-readable command/file manifests per version. |
| `evaluation/check9-hermes-host.mjs` | Check #9 (Hermes-first host integration). |
| `evaluation/check10-evidence.mjs` | Check #10 (independent evidence-bundle recomputation). |
| `tests/sourcing-robots-policy.test.mjs`, `tests/sourcing-robots-matcher.test.mjs`, `tests/sourcing-robots-redirects.test.mjs` | Robots decision table, matcher semantics, redirect handling. |
| `tests/sourcing-egress-denial.test.mjs`, `tests/sourcing-egress-invariant.test.mjs` | Denial-means-zero-content and the static egress invariant. |
| `tests/sourcing-ohshi-mapping.test.mjs`, `tests/sourcing-ohshi-bounds.test.mjs` | ohshi mapping/provenance/attribution and bounds/honesty. |
| `tests/sourcing-ohshi-live-*.test.mjs` | Live ohshi advisory checks (outside the score). |
| `tests/helpers/sourcing-harness.mjs`, `tests/fixtures/sourcing/` | Reviewer-owned harness and fixtures. |

## Related pages

- [Background index](background)
- [Design decisions](background--design-decisions)
- [Resume rebuild](background--resume-rebuild)
- [Discovery and sourcing](features--discovery-and-sourcing)
- [Job intake](features--job-intake)
- [Contracts](systems--contracts)
- [Cleanup opportunities](cleanup-opportunities)
