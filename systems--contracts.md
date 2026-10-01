# Contracts

Active contributors: Logani Bangun

## Purpose

`contracts/` plus `src/p3-contracts.js` define host-neutral, portable shapes for three artifacts: an application packet, a decision outcome record, and a bulk JSONL file drop. Validation is pure and offline — no MCP wiring, no store reads or writes, no network, no subprocess — so a future consumer can check shape before ever touching the live runtime. The validators never grant authority and never attest a remote action.

## Key abstractions

| Abstraction | Path |
| --- | --- |
| Packet, outcome, bulk-input JSON schemas | `contracts/packet.schema.json`, `contracts/outcome.schema.json`, `contracts/bulk-input.schema.json` |
| Pure validators and canonicalization | `src/p3-contracts.js` |
| Framing, currently-callable vs P4-future split, error vocabulary | `contracts/README.md` |
| Synthetic fixtures (no real people, postings, or credentials) | `contracts/examples/` |
| Live human authority the outcome contract binds to | `src/authority.js` |
| Live public-URL rule mirrored by `validatePublicUrl` | `src/discovery.js` |
| Regression gates | `tests/p3-contracts-regression.test.mjs` |

## How it works

### Packet

`PACKET_FORMAT` is `jobsss.packet/v1`. A packet is a portable snapshot of one application's composed materials: identity (`jobId`, positive integer `revision` — the packet/job revision for the portable format, not MCP authority), `components`, `asks`, `answers`, `checklist`, and a `readiness` flag. `PACKET_COMPONENTS` fixes the four component names — `resumePdf`, `coverLetter`, `answers`, `checklist` — each a portable relative path or `null` for missing.

`computePacketHash` hashes `sha256Hex(stableStringify(canonicalPacket(packet)))`. `stableStringify` recursively sorts keys and emits compact JSON, so the hash is stable across key order. `canonicalPacket` includes only `format, jobId, revision, components, asks, answers, checklist`; the hash itself, the `readiness` flag, timestamps, absolute paths, and secrets are excluded. A packet hash must already be lowercase — uppercase rejects as `content_hash_not_canonical` — while a wrong value rejects as `content_hash_mismatch`.

Completeness stays honest. An incomplete packet is a valid object with `readiness: 'incomplete'` and explicit `missing` coverage (null components, unanswered asks). `readiness: 'ready'` with missing coverage rejects as `fabricated_readiness`. Answers must link to real ask ids: an unanswered question stays missing, and an answer pointing at an unknown ask id rejects as `unlinked_answer`. Component paths pass `isPortableRelPath` — posix-style, no leading `/`, no drive prefix, no backslashes, no `.` or `..` segments, at most 512 chars — with violations rejected as `unsafe_path`. Any top-level `sent`, `submitted`, `applied`, `sentAt`, `submittedAt`, or `appliedAt` field rejects as `remote_attestation`. The plugin never invents PDF bytes and never claims readiness, sending, or applying.

### Outcome

`validateOutcome` checks a portable observation record bound to the trusted decide path. `action` must be one of the 12 trusted decision actions frozen in `src/p3-contracts.js` (the same enum as `contracts/outcome.schema.json`); an unknown action rejects as `unknown_decision_action`. Note the drift: `src/authority.js` carries 13 actions — `artifact.review_visual` is the later addition — so the portable outcome contract binds only the earlier 12. `id`, positive integer `revision`, and `contentHash` are required; the hash is lowercased before the hex check, mirroring `authority.js`. `actor` must be exactly `trusted_local`; anything else rejects as `untrusted_actor`, and MCP-shaped payloads carrying `tool` or `expectedRevision` reject as `missing_binding`. Optional `outcome`/`status` strings may not claim `sent`/`submitted`/`applied` as plugin-performed (`remote_attestation`).

These checks cover shape and binding format only. Staleness against live state stays in `src/authority.js`, and a validated outcome grants nothing. A P4 consumer would replay a record through the trusted CLI after re-verifying its binding, never through MCP; see [Authority](systems--authority).

### Bulk input

`parseBulkJsonl` reads a JSONL drop: one record per line, blank lines skipped. Hard limits fail the drop outright — `MAX_BULK_RECORDS` is 100 records, `MAX_BULK_BYTES` is 1048576 (1 MiB) per drop, `MAX_RECORD_TEXT_CHARS` is 100000 per record (`bulk_over_limit`, `record_over_limit`). Per-record errors are collected without aborting the whole drop.

Each record needs `provenance: 'host_provided'` (`invalid_provenance`) — the host supplies content; this validator never fetches — plus posting `text` and/or `url` (`missing_content`). `stagedPath`, when present, must pass `isPortableRelPath` (`unsafe_path`). `scanRecordStrings` rejects secret-bearing key names (api key, secret, token, password, bearer, credential, private key, client secret) and secret-looking values (`sk-live-`/`sk-test-`, `ghp_`, `xox…`, AWS `AKIA…`, PEM private key blocks) as `secret_like_field`, and rejects absolute or parent-referencing paths in auxiliary string fields as `absolute_path_leak` (`text`, `url`, and `note` are exempt because they legitimately contain slashes). Accepted records carry a `dedupKey` — SHA-256 of the posting text, the same idea as the `import_job` source hash — and repeats are reported in `duplicates` and kept once.

### Public URL rule

`validatePublicUrl` accepts public `http:`/`https:` only. It rejects `file:` and every other protocol (`unsafe_url_protocol`), embedded credentials (`credentialed_url`), private IPv4 ranges, loopback and `localhost`, IPv6 `::1`, `.local`/`.localhost`/`.internal`/`.invalid`/`.test` zones, and single-label hostnames (`non_public_host`). It mirrors `assertPublicJobUrl` in `src/discovery.js` — the live rule behind `import_job_url` — but gates record urls offline here; it does not feed the live intake path.

## Integration points

Nothing in the live runtime imports `src/p3-contracts.js`; only `tests/p3-contracts-regression.test.mjs` does, which search across `src/` and `tests/` confirms. That isolation is deliberate: the 61-tool MCP surface in `src/mcp.js`, the trusted CLI, and intake dedup in `src/domain.js` stay authoritative, and these validators mirror their rules for offline portable artifacts. [Security](security) covers the egress boundary the URL rule mirrors, [Data models](reference--data-models) documents the live store shapes, and [Architecture](overview--architecture) names boundary 5 that keeps authority out of MCP.

## Entry points for modification

To evolve a contract, edit the validator in `src/p3-contracts.js` and the matching schema in `contracts/`, keeping the error codes stable and both in sync. Every fixture in `contracts/examples/` must keep validating: the regression suite runs each example through the matching validator, and it also forbids vendor names and scraping terms across the whole `contracts/` tree. New limits or error codes need matching cases in `tests/p3-contracts-regression.test.mjs`.

## Key source files

| File | Role |
| --- | --- |
| `src/p3-contracts.js` | `PACKET_FORMAT`, `PACKET_COMPONENTS`, `sha256Hex`, `stableStringify`, `isPortableRelPath`, `canonicalPacket`, `computePacketHash`, `validatePacket`, `validateOutcome`, `validatePublicUrl`, `validateBulkRecord`, `parseBulkJsonl`, `MAX_BULK_RECORDS`/`MAX_BULK_BYTES`/`MAX_RECORD_TEXT_CHARS` |
| `contracts/packet.schema.json` | Packet shape: identity, four components, asks/answers linkage, readiness |
| `contracts/outcome.schema.json` | Outcome shape: 12-action enum, `actor: trusted_local`, `tool`/`expectedRevision` banned |
| `contracts/bulk-input.schema.json` | Record shape: `provenance: host_provided`, text/url `anyOf`, limits in `$comment` |
| `contracts/README.md` | Framing, P4-future consumption, stable error-code list |
| `tests/p3-contracts-regression.test.mjs` | Packet, outcome, and bulk gates; example validation; docs checks |

Related pages: [Authority](systems--authority), [Security](security), [Architecture](overview--architecture), [Job intake](features--job-intake), [Data models](reference--data-models).
