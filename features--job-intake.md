# Job intake
Active contributors: Logani Bangun

## Purpose

Job intake turns a posting into a profile-owned local job record. It accepts
inline content, a file staged under `PLUGIN_DATA`, or a public job URL. Intake
parses identity and compensation fields, preserves source text where required,
and deduplicates repeat imports without performing an application action.

## Key abstractions

| Name | File | One-line description |
| --- | --- | --- |
| Staged intake boundary | `src/domain.js` | `readIntakeText` and `allowedIntakeFile` limit file reads to `PLUGIN_DATA` or approved frozen fixtures. |
| Job parser | `src/discovery.js` | `parseJobText` extracts title, company, location, work model, compensation, URL, and description. |
| Job URL guard | `src/discovery.js` | `assertPublicJobUrl` accepts only credential-free public HTTP(S) URLs. |
| Portable URL validator | `src/p3-contracts.js` | `validatePublicUrl` mirrors URL protocol, credential, and host restrictions for portable artifacts. |
| Duplicate lookup | `src/discovery.js` | `findDuplicateJob` compares URL, source identity, or text identity in profile scope. |
| URL fallback | `src/discovery.js` | `urlImportFallbackJob` records a URL without claiming that content was fetched. |
| Greenhouse detail | `src/domain.js` | Optional detail input enriches Greenhouse imports while preserving the posting and raw detail. |

## How it works

`import_job` reads `text` or `content` first. When no inline value exists, it
reads `path`, `filePath`, or the staged resume-style path only when the real
file is inside `PLUGIN_DATA` or matches an approved frozen fixture. An
arbitrary absolute path fails with `unsafe_intake_path`. Empty input fails with
`missing_content`.

The parser reads Markdown headings and labeled lines. It recognizes title,
company, location, work model, source URL, and compensation labels such as
salary, base salary, and pay. Compensation also gets structured numeric
values. The stored inline description uses normalized intake text for parsing
and hashing, while the verbatim posting is retained for the job projection.
The job receives a profile-scoped id, `sourceHash`, and
`dedupeKeyForJob({ title, company, location })`. Re-importing the same content
returns the same job id with `deduped: true`. `list_jobs` reads all jobs owned
by the requested profile.

```mermaid
flowchart TD
    T[Inline text or PLUGIN_DATA file] --> P[parseJobText]
    U[Public HTTP(S) URL] --> G[URL and network guards]
    G --> F[fetch and parse]
    P --> N[Normalize identity and compensation]
    F --> N
    N --> D[Profile-scoped dedupe]
    D --> J[store.json and projections]
```

`import_job_url` calls `assertPublicJobUrl` before fetching. `file:` and other
schemes, embedded credentials, loopback, private, link-local, reserved, local,
and other non-public hosts are rejected. The portable
`validatePublicUrl` in `src/p3-contracts.js` also rejects single-label host
names. Network intake resolves the host and rejects non-public addresses
before content fetch. Redirect targets are checked on every hop, robots policy
is consulted before content, and the redirect limit is four hops. Failed,
oversized, disallowed, or unsafe responses fail with typed URL errors rather
than producing a fetched job. `normalizeJobUrl` returns a normalized URL or an
empty string for invalid input.

When a caller provides `greenhouseUrl`, `greenhouseDetailUrl`,
`greenhouseDetailFixture`, or an inline `greenhouseDetail` object, the
Greenhouse path is additive. A successful detail payload stores normalized
questions, documents, provenance, and raw detail. It fills only empty or
generic listing fields; authored title, company, location, work model, URL,
hash, and dedupe identity stay intact. A missing or failed detail read keeps
the posting and records an explicit degraded marker with empty questions and
documents. The detail path is sync and fixture-backed for `import_job`; it
does not block the normal posting import.

`urlImportFallbackJob` is the explicit degraded record for a URL when a caller
chooses not to fetch. It uses `Imported URL role`, records the safe URL, marks
`fetchStatus: recorded_only`, sets `requiresManualEnrichment: true`, and says
that content was not fetched. It must not be described as a fetched posting.

## Integration points

`src/mcp.js` exposes `import_job`, `import_job_url`, and `list_jobs`. The domain
layer owns profile checks and commits through `src/store.js`. Discovery helpers
also power saved searches and public Greenhouse or ohshi adapters. The
resulting job feeds [Fit scoring](features--fit-scoring), then local pipeline and
material workflows.

## Entry points for modification

Start with `src/domain.js` at `importJob`, `importJobUrl`, and `listJobs` for
tool behavior, source preservation, and profile ownership. Use
`src/discovery.js` for URL safety, parsing, dedupe, fetch policy, or Greenhouse
normalization. Update `src/p3-contracts.js` when portable URL rules must stay
aligned, then run the intake regression coverage.

## Key source files

| File | Role |
| --- | --- |
| `src/domain.js` | Public import operations, staged-file checks, Greenhouse linking, and job readback. |
| `src/discovery.js` | URL validation, fetch policy, parsing, fallback records, and duplicate matching. |
| `src/p3-contracts.js` | Portable public URL and artifact validators. |
| `src/store.js` | Job ids, hashes, dedupe keys, atomic commits, and projections. |
| `src/mcp.js` | Intake schemas, tool names, and handler dispatch. |
| `tests/intake-t3-regression.test.mjs` | Parser identity, work model, compensation, and repeat-import behavior. |

## Related pages

- [Features](features)
- [Getting started](overview--getting-started)
- [Architecture](overview--architecture)
- [Discovery and sourcing](features--discovery-and-sourcing)
- [Fit scoring](features--fit-scoring)
- [Persistence](systems--persistence)
- [Security](security)
- [Data models](reference--data-models)
- [MCP tool reference](api--tool-reference)
