# Glossary

Terms used across JobSSS code, docs, and this wiki. Where a term is a frozen contract value, the source file is cited.

## Plugin and platform

**Agent Plugins 1.0.0** — the manifest format used by `plugin.json` and `mcp.json`. The repository root is the canonical plugin; the installing host expands `${PLUGIN_DATA}` and `${PLUGIN_ROOT}` placeholders.

**`PLUGIN_DATA`** — the host-provided, writable directory that is the only durable state root. Holds `store.json`, `projections/`, and document payloads. The plugin directory itself stays read-only; removing `PLUGIN_DATA` removes the workspace entirely.

**MCP (Model Context Protocol)** — the stdio JSON-RPC 2.0 protocol the runtime serves (`src/mcp.js`). One server, `jobsss`, 61 tools.

**Skill** — the agent-facing instruction document `skills/jobsss/SKILL.md` plus its four references. The host loads it and routes intents to tools; it contains no executable policy.

**JobOS** — the earlier MIT-licensed project whose proven behavior was ported into JobSSS (`NOTICE` lists the mapped modules). Attribution is provenance, not a dependency: JobOS is never imported, resolved, or spawned at runtime.

**Companion plugins** — people-finder and contact-brief, separate optional Agent Plugins installed from the same generated pack. They own candidate discovery and contact evidence; JobSSS only records host-supplied results.

**Install surface** — a generated, metadata-only pointer a host installs from: `compat/hermes/find-people.pack.yaml`, `.agents/plugins/marketplace.json` (Codex), `agent-plugin/`. All are generated from `compat/install-pins.json`; none carries product bytes or grants consent.

## Domain vocabulary

**Proof point** — a resume-derived claim (summary, skills, metrics) recorded as a *candidate* requiring human verification via `./bin/jobsss decide --action proof.verify`. JobSSS never auto-verifies a proof. See [Profile and proof](features--profile-and-proof).

**Saved search** — a profile-owned recurring search over a public source, created by `create_saved_search` with an `adapter` of `greenhouse` or `ohshi` (`src/discovery.js`).

**Adapter** — a saved-search source implementation. `greenhouse` reads public Greenhouse boards by `boardToken`; `ohshi` reads the public ohshi.work intelligence listing (CC BY 4.0, attribution required).

**Fit score contract** — `jobos.fit-score.v1`, the frozen deterministic scoring contract in `src/scoring.js`: seven weighted dimensions (roleFit 28, domainFit 18, seniority 14, missionInterest 14, locationWorkModel 12, compensation 8, networkAccess 6), evidence-based reasons, and fail-closed eligibility. See [Fit scoring](features--fit-scoring).

**Eligibility (fail-closed)** — hard constraints disclosed with the score; an excluded role is never an actionable recommendation, and missing pay or authorization evidence is never permission to assume eligibility.

**Liveness** — how fresh a discovered posting is believed to be (`src/discovery.js` classifies live, stale, uncertain, gone from source hints and fetch recency).

**Decision handoff** — a non-authoritative marker created over MCP (`create_decision_handoff`) asking a human to complete something. It grants no authority and completes nothing.

**Blocked catalog** — the frozen list of human-only or out-of-scope tool names that must never appear on `tools/list` (e.g. `send_email`, `submit_application_form`, `mark_outreach_sent`, `approve_artifact`). Audited by the acceptance suite; see [Authority](systems--authority).

**Content hash binding** — a human decision binds to the exact entity `id`, `revision`, and SHA-256 `contentHash`; a stale binding persists nothing (`src/authority.js`).

**Claim ledger** — the inspectable list of source-linked claims (with quotes, owner IDs, original line pointers) produced when compiling a resume; `revise_resume` suppresses or prefers claims by ID, never by free text. See [Materials](features--application-materials).

**Resume designs** — the three PDF layouts `navy` (Navy Professional), `editorial` (Editorial Serif), and `scan` (Quick Scan), listed by `list_resume_designs` and rendered from one canonical content revision (`src/resume-browser.js`).

**Unsent** — every outreach draft carries `delivered: false` forever; only a human records a send, on the CLI.

**Freshness** — computed evidence currency (`current`/`stale`) on stored readbacks, drafts, and handoffs. It is not approval, and nothing is deleted or auto-regenerated when stale.

## Persistence

**Store** — the canonical `store.json`, `schemaVersion 2`, mutated only through `commitStore` with `expectedRevision` checks (`src/store.js`). A legacy v1 store migrates losslessly with ids preserved.

**Projections** — read-only JSON mirrors plus `audit.md` under `PLUGIN_DATA/projections/`, regenerated on every commit by `src/projection.js`. Derived, never canonical.

**Preparation batch** — `jobsss.preparation-batch/v1`, the bounded multi-job request behind `prepare_applications_batch` (`src/composition.js`): up to five jobs, per-item statuses (`prepared`, `partial`, `failed`, `blocked`, `duplicate`, `skipped`), provider-neutral contact evidence.

**Contact brief** — `contact-brief.v1`, the documented JSON shape the companion contact-brief plugin emits; `import_contact` parses it natively, preserving attribution. A provider-reported address is recorded as `provider_reported`, never as a verified mailbox.

## Packaging and evidence

**SEA (single executable application)** — the Node mechanism behind standalone builds: the runtime is bundled and injected into a real official Node executable with postject (`src/sea-build.js`, `src/packaging.js`).

**postject** — the pinned SEA injector; version, URL, and SHA-256 live in `src/packaging.lock.json`.

**`JOBSSS_NATIVE_CACHE`** — environment variable pointing the `evidence` command at an empty external cache directory for locked downloads; the plugin tree is never written.

**Native evidence** — `evidence/native-validation.json`, the canonical artifact proving native-format validation of release binaries across platforms. Any change to runtime bytes invalidates it, and gate B67 requires two fresh processes with separate empty caches to emit byte-identical JSON.

**`verified` vs `unverified`** — truth labels. `verified` means proven by real execution on a matching host; everything built only from cross-built or structural inputs stays `unverified` no matter how strong the check.

**Pass bar / B-checks** — `BENCHMARK.md`, the frozen reviewer-owned acceptance suite: 70 gates, B1–B70, pass/fail only, no partial credit, never edited to look green. The sourcing mission adds `docs/BENCHMARK-sourcing-v1..v4.md`.

**Sourcing** — the outbound-fetch discipline for discovery: public addresses only, robots.txt policy respected and cached, egress denied elsewhere. See [Sourcing mission](background--sourcing-mission) and [Security](security).
