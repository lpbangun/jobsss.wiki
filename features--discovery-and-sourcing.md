# Discovery and sourcing
Active contributors: Logani Bangun

## Purpose

Discovery finds public job listings through narrowly defined sources and records normalized results in the local store. It keeps a listing separate from an application: a discovery run creates database-only job records until a person saves or pursues one.

The allowed sources are public Greenhouse boards and the public ohshi.work intelligence listing. The network boundary is fail-closed and evaluates a site's `robots.txt` policy before it requests listing content.

## Key abstractions

| Name | File | One-line |
| --- | --- | --- |
| Saved search | `src/discovery.js` | A profile-owned adapter configuration with an effective fit floor and stable identity. |
| Discovery run | `src/discovery.js` | A normalized, counted result for one search, including fetch and import errors. |
| Public-resource choke point | `src/discovery.js` | The sole public-content fetch path, with URL, DNS, robots, redirect, size, and throttle controls. |
| Greenhouse adapter | `src/discovery.js` | Reads public board data or a staged fixture and maps it to discovery jobs. |
| ohshi adapter | `src/discovery.js` | Reads the intelligence endpoint, maps records, paginates, and retains CC BY attribution. |
| Liveness handoff | `src/discovery.js` | Classifies listing evidence for later human review without claiming an application outcome. |

## How it works

```mermaid
flowchart LR
  A[Saved search] --> B[Adapter]
  B --> C[Public URL and robots policy]
  C --> D[Fetch or staged fixture]
  D --> E[Normalize and classify liveness]
  E --> F[Dedupe]
  F --> G[Database-only job record]
  G --> H[Save, skip, archive, or pursue]
```

`create_saved_search`, `list_saved_searches`, `search_jobs`, and `daily_discovery` are implemented in `src/domain.js` over the store helpers in `src/discovery.js`. Search identity includes adapter configuration and the effective `minFit` value actually stored on the search. Searches differing only in that floor are distinct; this prevents accidental deduplication.

`search_jobs` resolves one owned saved search, fetches its source, then commits its normalized run. `daily_discovery` fetches every saved search independently and retains each source error. One failed source therefore does not abort other results. Each run reports counts, jobs, errors, and a `succeeded`, `partial`, or `failed` status.

The `greenhouse` adapter accepts a public `boardToken` for the Greenhouse boards API. Its offline path, `fetchGreenhouseOffline`, reads JSON fixtures staged under `PLUGIN_DATA`; fixture resolution rejects traversal, external paths, escaping symlinks, missing files, and non-files. This makes normalization testable without a network request. Greenhouse detail handling can also use the confined staged filename `GREENHOUSE_DETAIL_FIXTURE_NAME`, and `normalizeGreenhouseDetail` derives questions and required document kinds from detail payloads.

The `ohshi` adapter reads `https://ohshi.work/api/v1/intelligence` with `view=jobs`, `status=verified_open`, optional filters, and cursor pagination. It bounds pages and response sizes, stops cursor cycles, deduplicates rows, reports `partial` when incomplete, and maps canonical URL, source ID, provider, status, timestamps, and description. Live ohshi results are public-verified-open listing evidence. Adapter output retains CC BY 4.0 attribution for ohshi.work redistribution.

Before any public content request, the fetch path rejects non-public, credentialed, non-HTTP(S), and unsafe DNS targets. It fetches `<origin>/robots.txt` with the same non-empty JobSSS user-agent used for content, parses applicable user-agent rules, evaluates the target path, and follows redirects only after a policy decision for each hop. Cached policies live at `PLUGIN_DATA/cache/robots/<hash>.json`, keyed by origin and user-agent. Valid policies cache for 24 hours; unreachable failures cache for five minutes. Origin queues apply crawl delay, and `Retry-After` throttles a 429 origin. Invalid policy yields `policy_invalid`; 401 and 403 yield `policy_unreadable`; 429, 5xx, transport, and throttled-policy failures yield `policy_unreachable`. A denied path yields a `policy_*` error and no content request.

`classifyLiveness` creates `active` listing evidence when a current public ATS hint exists. `listingLiveness` sets `LIVENESS_FRESH_MS` to 24 hours; manual or insufficient evidence produces `uncertain` through `manualUncertainLiveness`. `postingLivenessHandoff` emits the constrained downstream contract. Treat liveness as active, expired, or uncertain, not proof that a job remains available.

Deduplication first prefers the same public URL, then source plus source ID, and then constrained text records. Discovery imports set `discovered: true`, `saved: false`, and `status: new`; they do not create folders or application artifacts. `save_job`, `skip_job`, and `archive_job` provide triage. See [Job intake](features--job-intake) and [Pipeline and review](features--pipeline-and-review) for the later lifecycle.

## Integration points

The MCP tool definitions in `src/mcp.js` expose the domain operations. Persistent searches, jobs, runs, liveness, and attribution stay under `PLUGIN_DATA`; see [Persistence](systems--persistence) and [Data models](reference--data-models).

All runtime egress is constrained to the discovery choke point in `src/discovery.js`. The denial and invariant coverage in `tests/sourcing-egress-denial.test.mjs`, `tests/sourcing-egress-invariant.test.mjs`, `tests/sourcing-robots-*.test.mjs`, `tests/helpers/sourcing-harness.mjs`, and `tests/sourcing-ohshi-*.test.mjs` checks that no alternate source bypasses the policy gate. The frozen sourcing evaluator in `docs/BENCHMARK-sourcing-v4.md` describes those boundaries. See [Security](security) and [Sourcing mission](background--sourcing-mission).

## Entry points for modification

Add a source only by extending the supported adapter set, normalization path, saved-search identity, and policy-gated fetching in `src/discovery.js`. Do not add direct network calls elsewhere or convert discovery into application creation. Update the corresponding tool surface and offline fixtures when an adapter contract changes.

## Key source files

| File | Responsibility |
| --- | --- |
| `src/discovery.js` | Source adapters, public fetch policy, liveness, dedupe, saved searches, and run execution. |
| `src/domain.js` | Transactional domain entry points and per-search fault isolation. |
| `src/mcp.js` | MCP tool registration. |
| `skills/jobsss/SKILL.md` | Agent-facing discovery and save workflow guidance. |
| `docs/BENCHMARK-sourcing-v4.md` | Frozen sourcing evaluation and egress requirements. |
| `tests/sourcing-egress-denial.test.mjs` | No-content-on-denial coverage. |
| `tests/sourcing-ohshi-mapping.test.mjs` | ohshi mapping, attribution, and partial-result coverage. |
