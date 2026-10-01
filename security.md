# Security model
Active contributors: Logani Bangun

## Purpose

JobSSS runs unattended next to a host agent, so its trust boundary is drawn around three things: what the process may read and write on disk, what it may fetch from the network, and what it may claim as done. This page documents each boundary as a threat-oriented rule with the code that enforces it, so a reviewer can tell an accepted risk from a gap. Every guarantee below is enforced by shipped code and by a reviewer-owned test; no guarantee is claimed beyond what the code does.

The design assumes the host can send arbitrary JSON-RPC arguments and that model output may try to assert authority. It does not assume the user's filesystem, the open internet, or the local browser are friendly.

## Directory and key abstractions

| Path or abstraction | Boundary it enforces |
| --- | --- |
| `src/store.js` | `ensureDataDir` confines state to `PLUGIN_DATA`; `commitStore` implements locking, stale-revision rejection, confinement, and atomic multi-file writes; `redactSecrets` scrubs secrets from every durable and derived write. |
| `src/domain.js` | `allowedIntakeFile` and `readIntakeText` restrict staged resume and job intake to `PLUGIN_DATA` or the frozen fixture hashes. |
| `src/relationships.js` | `importContact` restricts staged contact files to `PLUGIN_DATA` and never promotes a provider-reported address to a verified mailbox. |
| `src/discovery.js` | Public URL validation (`assertPublicJobUrl`, `assertPublicNetworkUrl`), the robots policy decision, redirect handling, and the single egress choke point. |
| `src/authority.js` | The trusted local decision surface; MCP can only list and create non-authoritative handoffs. |
| `src/p3-contracts.js` | Offline portable validators, including `validatePublicUrl`, for packet, outcome, and bulk file-drop artifacts. |
| `src/resume-browser.js` | Local Chrome/Edge print adapter that never navigates to an employer site. |
| `src/packaging.js`, `src/packaging.lock.json` | Checksum-pinned build inputs for standalone releases. |
| `src/mcp.js` | Advertised-tool allowlist and pre-dispatch input validation. |

## How it works

### State isolation under PLUGIN_DATA

`ensureDataDir` resolves the requested directory, creates it, resolves its real path, and refuses any path equal to or inside the installed plugin tree with `unsafe_data_dir`. Every durable write goes through `commitStore`, which writes the canonical `store.json`, the aggregate `projections/*` files, and the derived `jobs/<id>/job.json`, `applications/<jobId>/application.json`, and workspace Markdown projections beneath that directory only. The plugin invariant is that no user state is written into the plugin directory, and `tests/jobsss-mcp-compat.test.mjs` snapshot-compares the plugin tree and real user state before and after a live MCP session to prove it.

Projection paths face a second check: symlinks and junctions are rejected, non-directory components are rejected, and any component whose real path escapes `PLUGIN_DATA` rejects the whole transaction with `unsafe_projection_path`. That check runs on directory chains before anything is staged, so a rejected escape never bumps `revision` or changes state. Leaf files are written temp-plus-rename, which replaces an existing leaf symlink rather than following it.

### No arbitrary file paths

Three intake surfaces can name a file, and all three are confined:

- Resume and job intake (`readIntakeText` → `allowedIntakeFile`) resolves the real path and accepts it only when it is inside `PLUGIN_DATA` or when its content hash matches one of the two frozen Gate 0 fixtures (`profile-resume.md`, `job-posting.md`). Anything else fails with `unsafe_intake_path`; non-regular files are rejected too. Inline content is always available as the alternative.
- Contact intake (`importContact`) resolves the real path and rejects anything outside `PLUGIN_DATA` with `arbitrary_path`, verified by `tests/contact-brief-import-regression.test.mjs`.
- Staged discovery fixtures (`resolveDiscoveryFixturePath`) resolve relative paths against `PLUGIN_DATA`, never the process working directory, and reject `..` traversal, symlinks that escape the directory, missing targets (`fixture_not_found`), and non-files (`fixture_read_error`) with `fixture_outside_data_dir`.

The portable contracts add a fourth layer for host-supplied bulk drops: `isPortableRelPath` in `src/p3-contracts.js` rejects absolute paths, drive letters, backslashes, and `..` segments before a record is ever accepted.

### Public URL validation and redirects

Live URL intake starts at `assertPublicJobUrl` in `src/discovery.js`. It accepts only `http:` and `https:`, rejects embedded credentials (`credentialed_url`), and rejects `localhost`, `.localhost`, `.local`, `.internal`, `.home.arpa`, and any blocked IP literal: IPv4 loopback, private, link-local, CGNAT, multicast, and reserved ranges, plus IPv6 loopback, unique-local, link-local, multicast, and documentation prefixes. `assertPublicNetworkUrl` then resolves the hostname and requires every returned address to be public, failing with `url_dns_error` or `non_public_address`. This closes DNS-rebinding style redirects to internal addresses.

Content fetches use `redirect: 'manual'` with at most four hops (`url_redirect_error` past that), and each hop is re-validated through `assertPublicNetworkUrl` and re-decided by the robots policy before its body is read. Responses are size-limited before parsing: 2 MiB by default, 10 MiB for the public Greenhouse board API, and 8 MiB for the ohshi.work intelligence source, with a `Content-Length` pre-check and a post-read byte check (`url_response_too_large`). Non-2xx responses fail as `url_http_error`, and each request carries a 12-second timeout.

```mermaid
flowchart TD
  A[import_job_url, search_jobs, daily_discovery] --> B[assertPublicJobUrl: scheme, credentials, host literal]
  B --> C[assertPublicNetworkUrl: DNS lookup, every address must be public]
  C --> D[decideRobots: read origin/robots.txt first]
  D -->|disallow| X[policy_disallowed, zero content requests]
  D -->|unreadable, unreachable, or throttled| Y[fail closed, zero content requests]
  D -->|allow| E[fetch content with redirect manual]
  E -->|3xx, up to four hops| F[re-validate and re-decide the next hop]
  F --> C
  E -->|2xx| G[enforce size limit, then parse]
```

`validatePublicUrl` in `src/p3-contracts.js` is a different function for a different job. It is an offline, pure validator that mirrors these host and scheme rules for portable packet, outcome, and bulk file-drop artifacts so a consumer can check shape before touching the live runtime. It performs no fetch, takes no lock, and is not the live intake path. Live URL intake always goes through discovery's `assertPublicJobUrl` plus the DNS check above.

### Robots and egress control

Every outbound request in the product leaves through one call site: `await fetchImpl(...)` inside `fetchPublicResource` in `src/discovery.js`. `tests/sourcing-egress-invariant.test.mjs` walks the `src/` and `bin/` trees, enumerates every egress construct (`globalThis.fetch`, bare `fetch(`, Node network imports, `http.get`, `XMLHttpRequest`), and fails if any hit is not on the frozen, reasoned allowlist. The same test asserts that exactly one `await fetchImpl(` call exists and that exactly one module references `globalThis.fetch` or imports a Node network module. A second call site is a bypass even when every behavioral test still passes.

Before any content request, `decideRobots` fetches `<origin>/robots.txt` with the user agent `JobSSS standalone (+human-initiated public intake)`. The decision table (fixture `tests/fixtures/robots-decisions.json`, asserted by `tests/sourcing-robots-policy.test.mjs`) is:

- HTTP 404 means allow; HTTP 200 is parsed into allow/disallow rules and crawl-delay, with the path evaluated per request, longest-pattern wins, `$` anchors honored, and `*` wildcards expanded.
- HTTP 401 or 403 is `policy_unreadable`; HTTP 429 records the `Retry-After` window (capped at five minutes) and returns `policy_unreachable`; HTTP 5xx is `policy_unreachable`; a network, DNS, or TLS failure is `policy_unreachable`; malformed robots text (NUL bytes, no user-agent group) is `policy_invalid`.
- Unreadable or unreachable policy fails closed. `tests/sourcing-egress-denial.test.mjs` proves a denial produces zero content requests from every entry point (`fetchPublicJob`, `fetchGreenhousePublic`, `fetchApplicationDetail`, and both saved-search adapters), and that an unreachable policy denies even when the content response would have succeeded.

Decisions are cached per origin plus user agent under `<PLUGIN_DATA>/cache/robots/`, with a 24-hour TTL and a 5-minute failure TTL, so a fresh process reuses a persisted allow instead of refetching. Requests to one origin are serialized through a per-origin queue and spaced by the policy's crawl-delay, which is capped at 60 seconds. Redirect hops are decided on their own origin, and `tests/sourcing-robots-redirects.test.mjs` asserts the policy request precedes the content request on every hop.

### Secret redaction

`redactSecrets` in `src/store.js` is applied to the JSON text of every MCP success result, every MCP error result, every durable write through `commitStore` — including the canonical store itself and all projections — and every `./bin/jobsss decide` print. It replaces values of environment variables whose names look secret-bearing (`secret`, `token`, `api_key`, `passwd`, `password`, `auth`, `private`) when the value is at least eight characters, `sk-` tokens, and PEM private key blocks. Ordinary resume and posting text is preserved for local scoring.

This is a defense-in-depth scrub, not an authorization boundary: it is pattern- and key-name-based, so a secret stored under an innocuous variable name is not detected. The related contract-level scan in `src/p3-contracts.js` rejects secret-looking field names and values in host-supplied bulk drops (`secret_like_field`) and absolute path leakage (`absolute_path_leak`).

### expectedRevision and atomic writes

`commitStore` is a serialized read-modify-write transaction. It takes an exclusive `jobsss.lock` created with `open(..., 'wx')`; if the lock names a live process id it fails with `store_locked` instead of writing concurrently, and a stale lock from a dead process is removed and retried (three attempts). Callers that accept `expectedRevision` get `stale_revision` when it does not match the on-disk revision, so a stale snapshot cannot silently overwrite newer state. `archive_profile` and `restore_profile` require a positive integer `expectedRevision` outright (`expected_revision_required`).

The write itself stages every file next to its target, then renames each into place while the lock is held, moving any pre-existing target to a unique backup first so a malicious leaf symlink is never followed. On any exception it rolls back the committed files, restores backups, and removes temp and backup files. The canonical `store.json` is renamed last as the logical commit point. Cross-file crash atomicity is explicitly not claimed: a hard kill between renames can leave a mix of old and new files, which plain POSIX renames cannot prevent. The claimed guarantee is accurate exception rollback and leftover cleanup while the lock is held.

### Human authority boundary

MCP can list pending decisions (`list_decision_handoffs`) and create non-authoritative handoff markers (`create_decision_handoff`). It cannot complete one. Completion exists only on the trusted local CLI `./bin/jobsss decide`, which requires `--action`, `--id`, `--revision`, and a lowercase SHA-256 `--content-hash`. `applyHumanDecision` validates the binding against a snapshot and then re-validates it under the exclusive lock, so two concurrent decisions on one entity produce a typed stale conflict (`stale_revision`, `content_hash_mismatch`) rather than an overwrite. Actions are restricted to the entity type (`decision_action_incompatible`), and resume draft approval additionally requires stored PDF QA, a recorded visual review, valid claim ownership, and every cited proof point verified (`resume_qa_incomplete`, `resume_visual_review_required`, `resume_evidence_ownership`, `resume_proof_unverified`).

MCP-side forgery is closed by construction. Approval flags, `authority` labels, and environment variables such as `JOBSSS_AUTHORITY` are ignored; `tests/jobsss-authority.test.mjs` sends them and asserts that proofs stay unverified, artifacts stay unapproved, and no forged audit entry appears. `update_application_status` rejects `applied`, `submitted`, `sent`, and `approved` with `external_status_forbidden`, and MCP returns the fixed message `blocked human-only status is not available to MCP`. The frozen human-only catalog and the application-form triple are not advertised at all. Every recorded decision is attributed to `trusted_local` in the audit trail; JobSSS never claims it sent, submitted, applied, approved, or interviewed on the human's behalf.

### No browser automation and no sending

No tool sends, submits, schedules, or drives an employer site. Sending, submission, scheduling, and browser automation are blocked names, not deferred capabilities. The one browser process the product starts is the local resume PDF export in `src/resume-browser.js`: it detects a local Chrome or Edge executable (or `JOBSSS_RESUME_BROWSER`), writes plugin-generated HTML to a private temp directory with mode `0o600`, and launches the browser headless against a `file:` URL only. The generated HTML carries `Content-Security-Policy: default-src 'none'; style-src 'unsafe-inline'`, and the launch flags include `--host-resolver-rules=MAP * ~NOTFOUND` so the browser cannot resolve or reach any network host. A missing browser fails with `resume_renderer_unavailable`; the native renderer cannot silently replace a resume PDF.

### Locked release inputs

Standalone release builds take their inputs from `src/packaging.lock.json` (`jobsss-packaging-lock/v1`), which pins Node 22.22.3, the postject SEA injector with its exact SHA-256, and, per target, the official Node archive checksum and the extracted executable checksum. `--node-binary` accepts only the official executable whose SHA-256 matches the pinned `executableSha256` for that target; the exact hash is enforced before injection, so an arbitrary binary cannot be smuggled into a release. An existing code-signature is not preserved: the certificate-table directory is zeroed in a private copy and the pinned postject drops the certificate bytes, so a Windows `node.exe` is staged unsigned and must be re-signed on a matching Windows host. Targets built only from cross-built official inputs, or on a host that cannot be exercised, are labeled `unverified` and never `verified`. The independent native-format validators (pefile, macholib, altgraph) are build- and test-only, downloaded into a caller-selected cache, and never committed.

Runtime bytes are also evidence-bound: any change to `bin/`, `src/`, or the `plugin.json` version invalidates `evidence/native-validation.json`, and frozen gates B67 and B70 require a regenerated artifact whose SHA-256 is cited in `RELEASE_REPORT.md` and `PRODUCTIZATION_REVIEW.md`. Weakening that check to hide a stale artifact is explicitly out of bounds.

## Integration points

The boundaries above are exercised by tests that spawn the real launcher and real CLI: `tests/jobsss-mcp-compat.test.mjs` for isolation and launch, `tests/jobsss-authority.test.mjs` for the decision binding, `tests/sourcing-egress-invariant.test.mjs`, `tests/sourcing-egress-denial.test.mjs`, `tests/sourcing-robots-policy.test.mjs`, and `tests/sourcing-robots-redirects.test.mjs` for egress and robots, `tests/jobsss-integrity.test.mjs` for projection confinement and redaction, and `tests/jobsss-persistence.test.mjs` for revision and stale-write rejection. `BENCHMARK.md` is the frozen pass bar: B14–B17 cover lossless migration, serialized writes with stale-update rejection, arbitrary-path rejection, and secret-safe projections; B27 covers projection confinement and redaction; B36–B40 cover the human authority boundary; and B67 and B70 bind release evidence to its artifact hash. The robots and egress controls are the sourcing rubric checks #2, #3, #5, and #6 in `docs/BENCHMARK-sourcing-v1.md`.

## Entry points for modification

New filesystem intake must resolve a real path and compare it against `PLUGIN_DATA` before reading, following the shape of `allowedIntakeFile` and `resolveDiscoveryFixturePath`. New network access is not a local change: it must go through `fetchPublicResource` in `src/discovery.js`, satisfy the robots decision, and be added to the frozen allowlist in `tests/sourcing-egress-invariant.test.mjs` with a written reason. New durable writes belong inside a `commitStore` transaction so locking, confinement, stale-revision rejection, redaction, and rollback apply. New authoritative actions belong in `TRUSTED_DECISION_ACTIONS` and `applyHumanDecision` in `src/authority.js`, never on the MCP surface.

## Key source files

| Path | Why it matters |
| --- | --- |
| `src/store.js` | Confinement, locking, stale-revision rejection, atomic multi-file commits, redaction. |
| `src/discovery.js` | Public URL validation, DNS checks, robots decisions, caching, redirects, the single egress call. |
| `src/domain.js` | Staged intake allowlist and frozen fixture hashes. |
| `src/relationships.js` | Contact staging confinement and provider-reported (never verified) addresses. |
| `src/authority.js` | Trusted decision actions, binding validation, approval gates. |
| `src/resume-browser.js` | Local-file-only browser print with blocking launch flags. |
| `src/p3-contracts.js` | Offline portable validators, including `validatePublicUrl`. |
| `src/packaging.lock.json` | Pinned Node, injector, and per-target checksums. |
| `tests/sourcing-egress-invariant.test.mjs` | The egress allowlist and single-choke-point invariant. |

## Related pages

- [Human authority](systems--authority)
- [Persistence](systems--persistence)
- [Discovery and sourcing](features--discovery-and-sourcing)
- [MCP protocol](api)
- [Tool reference](api--tool-reference)
- [Packaging and release](systems--packaging-and-release)
