# Patterns and conventions

How JobSSS code is written. These conventions are enforced by tests as much as by review, so a change that breaks one usually fails the acceptance suite rather than a style check.

## Language and structure

- **Plain ESM JavaScript**, no TypeScript, no build step, no transpiler. `package.json` declares only `"type": "module"` and `engines.node >= 22`; there are zero npm dependencies, and that is a design invariant, not an accident.
- **One module per concern** in `src/`, each exporting plain functions. There are no classes and no framework; the largest modules are `src/discovery.js` (1,575 lines) and `src/domain.js` (1,305 lines).
- **`dataDir`-first signatures.** Every domain entry point takes the data directory as its first argument: `export function importJob(dataDir, args = {})`. This keeps every function honest about where state goes and makes `PLUGIN_DATA` the only writable root by construction.
- **Frozen catalogs.** Enumerated vocabularies are `Object.freeze`d consts at module top: `FIT_DIMENSION_WEIGHTS` (`src/scoring.js`), `APPLICATION_LOCAL_STATUSES`, `ANSWER_SENSITIVITIES` (`src/workflows.js`), `STORY_STATES` (`src/relationships.js`), `EVIDENCE_CLASSES` (`src/composition.js`), `SUPPORTED_SAVED_SEARCH_ADAPTERS` (`src/discovery.js`). Never widen one without tracing every consumer and the frozen tests that pin it.

## Errors

Typed errors are the rule. A helper builds them (`src/domain.js`):

```js
function error(code, message) {
  return Object.assign(new Error(message), { code });
}
```

Callers throw `error('unsafe_intake_path', '...')`, and codes are stable, snake_case contract surfaces (see [API](api) for the error taxonomy). Three layers to keep straight:

- **Business failures** are thrown with a `code` and surface as tool results with `isError: true` — visible to the model, not a protocol fault (`src/mcp.js`).
- **Protocol failures** use JSON-RPC codes: `-32700` for unparseable frames, `-32600` for invalid envelopes, `-32602` for bad params (including explicit `null` where `{}` is the default).
- **Fail closed.** When evidence is missing, throw or report `unknown` rather than guessing. The release pipeline's `refusing to build from an unpinned base` is the same philosophy applied to bytes.

## State mutation

All mutations go through one choke point. `src/domain.js` wraps writes:

```js
function mutate(dataDir, args, operation) {
  const committed = commitStore(dataDir, { expectedRevision: expected(args) }, store => {
    return operation(store);
  });
  // result carries the new revision for the caller's next expectedRevision
}
```

`commitStore` (`src/store.js`) takes the lock, checks `expectedRevision` (stale callers persist nothing), runs the mutation, writes `store.json` atomically, and regenerates projections. Never write to `PLUGIN_DATA` outside this path, and never write anywhere else at all.

## Honesty vocabulary

These property names are contracts used across modules; do not rename or repurpose them:

- `delivered: false` on every outreach draft, forever.
- `humanApproved: false` with mailbox `not_checked` on imported contacts.
- `draft_needs_verification` on interview stories until a human verifies.
- `provider_reported` for contact addresses a provider claims; never `verified`.
- `verified` / `unverified` truth labels, with `verified` meaning proven by real execution.
- `freshness: { status, reasons }` for evidence currency, which is never approval.

A corollary: never claim a send, submission, approval, applied attestation, or deferred capability anywhere in code, docs, or tool descriptions. The blocked catalog in `skills/jobsss/references/human-only-handoffs.md` and the audits in `tests/jobsss-integrity.test.mjs` enforce this.

## Attribution and provenance

Ported concepts carry attribution comments at the top of the file (e.g. `src/mcp.js` cites JobOS `src/mcp.js` for framing concepts). `NOTICE` maps the port lineage. Third-party data carries its license into state: ohshi.work results keep their CC BY 4.0 attribution string (`src/discovery.js`). When you port, adapt, or embed, carry the attribution with it.

## Documentation and generated surfaces

- `README.md` and `INSTALL.md` describe behavior; `BENCHMARK.md` and `docs/BENCHMARK-sourcing-*.md` are frozen and reviewer-owned — never edit them (see [Testing](how-to-contribute--testing)).
- Generated directories (`agent-plugin/`, `codex-pack/job-search-stack/`, `.agents/plugins/marketplace.json`, `compat/hermes/find-people.pack.yaml`) are outputs of `scripts/build-*.mjs`. Never hand-edit them; `--check` parity tests fail on drift. Regenerate with the script and commit the result.
- Evidence currency: any change to runtime bytes (`bin/`, `src/`, or the `plugin.json` version) invalidates `evidence/native-validation.json`. Regenerate it with the pinned `evidence` command and update the SHA-256 cited in `RELEASE_REPORT.md` and `PRODUCTIZATION_REVIEW.md`; gates B67/B70 assert this.

## Writing style in this codebase

Comments explain *why*, not *what*, and they are dense in the safety-critical paths (`src/authority.js`, `src/p3-contracts.js`). File headers state the module's contract and attribution. When a behavior is deliberate (fail-closed, unverified labels, reconciliation rules), say so at the site — a future reader's first instinct will be to "fix" it.

Related pages: [Development workflow](how-to-contribute--development-workflow), [Testing](how-to-contribute--testing), [Debugging](how-to-contribute--debugging), [Tooling](how-to-contribute--tooling).
