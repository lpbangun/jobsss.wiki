# Design decisions

Active contributors: Logani Bangun

## Purpose

JobSSS is not a generic job-search app that happens to run in an agent. Its
shape is the result of seven deliberate decisions, each of which can be read
directly out of the source and the frozen bars. This page records those
decisions, the evidence for them, and — where the project has moved since a bar
was written — what is historical versus current.

Repository root for every path below: `/home/pb_logani/projects/Jobsss plugins/jobsss`

## The seven decisions

| # | Decision | Load-bearing source |
| --- | --- | --- |
| 1 | [Standalone port from JobOS, but no runtime dependency](#1-standalone-port-from-jobos-but-no-runtime-dependency) | `NOTICE`, `src/*.js` headers, `BENCHMARK.md` intro |
| 2 | [One durable data root](#2-one-durable-data-root) | `mcp.json`, `src/store.js`, `AGENTS.md` |
| 3 | [Human-authority split](#3-human-authority-split) | `src/authority.js`, `src/mcp.js` |
| 4 | [Deterministic, evidence-grounded scoring](#4-deterministic-evidence-grounded-scoring) | `src/scoring.js` |
| 5 | [Generated thin adapters](#5-generated-thin-adapters) | `compat/install-pins.json`, `scripts/build-install-surfaces.mjs`, `src/compat-probe.js` |
| 6 | [Truthful verified / unverified labels](#6-truthful-verified--unverified-labels) | `compat/matrix.json`, `src/packaging.js` |
| 7 | [Pinned, deterministic release design](#7-pinned-deterministic-release-design) | `src/packaging.js`, `src/packaging.lock.json`, `src/sea-build.js`, `evidence/native-validation.json` |

## 1. Standalone port from JobOS, but no runtime dependency

**Decision.** JobSSS reimplements proven JobOS behavior as a self-contained
Agent Plugin. The runtime never resolves, imports, or spawns `jobos`.

**Why.** The original foundation bar assumed a JobOS installation on `PATH`.
That made the plugin un-shippable as a single portable artifact and coupled a
solo-maintained product to an installation it does not control.

**Evidence.**

- `NOTICE` names the exact JobOS modules whose behavior was ported: `src/mcp.js`
  (MCP framing), `src/profiles.js`, `src/jobs.js`, `src/scoring.js`,
  `src/workflows.js` / `src/tracking.js`, and `src/db.js` / `src/workspace.js`.
  It states JobOS "remains read-only and unmodified; it is not required at
  runtime and is never spawned or imported."
- Each runtime module carries its own attribution header. For example
  `src/scoring.js` cites JobOS `finalizeFitScore` and `deterministicProposal`;
  `src/discovery.js` cites JobOS `src/discovery/http.js`, `src/jobs.js`, and
  `src/discovery/adapters.js`; `src/store.js` cites `src/db.js`,
  `src/workspace.js`, and `src/profiles.js`.
- `BENCHMARK.md` opens by stating the runtime "must not resolve or require a
  JobOS executable, installation, source tree, or files", and that JobOS at
  `/tmp/job-app` is a read-only reference.
- `AGENTS.md` keeps this as an invariant: "Standalone: one skill, one MCP server
  (`jobsss` via `./bin/jobsss mcp --data ${PLUGIN_DATA}`); runtime never resolves
  or spawns `jobos`."

**History.** The repository opened on 2026-08-24 with the JobOS-on-PATH
foundation (`985b186`). The next day, `58d78ee` ("Make JobSSS standalone")
introduced `bin/jobsss` and the first `src/` modules, superseding the
foundation bar while preserving B1–B4. B5 was corrected to the standalone launch
contract, and B6–B13 became the standalone live proofs.

**Current behavior.** One skill (`skills/jobsss/SKILL.md`) and one MCP server
(`bin/jobsss mcp --data ${PLUGIN_DATA}`). The frozen gate suite runs with JobOS
absent from `PATH`; the reviewer-owned live-MCP helper traps JobOS resolution so
a regression fails rather than silently passing.

## 2. One durable data root

**Decision.** All durable state lives under the host-provided `PLUGIN_DATA`
directory. Nothing is written into the plugin tree.

**Why.** A plugin directory may be read-only, shared, or replaced on upgrade.
A single host-provided root makes state portable, isolated per installation, and
auditable.

**Evidence.**

- `mcp.json` declares the single server with
  `"args": ["mcp", "--data", "${PLUGIN_DATA}"]`. The host expands the variable;
  the plugin never chooses its own storage location.
- `src/store.js` describes itself as "versioned, serialized, atomic persistence
  under PLUGIN_DATA" with write serialization, atomic tmp-plus-rename commits,
  a lock file, and a `revision` guard.
- The sourcing policy cache is placed under the same root
  (`PLUGIN_DATA/cache/robots/<hash>.json`), so even network policy state has one
  home — see [Sourcing mission](background--sourcing-mission).
- `AGENTS.md`: "State isolation: all durable state under `PLUGIN_DATA`; never
  write into the plugin directory." `BENCHMARK.md` requires portable, relative,
  path-free evidence with no build-user, home, workspace, or scratch paths.

**Current behavior.** `store.json` is the canonical state at schema version 2,
with readable JSON projections and an `audit.md` mirror written beside it.
Legacy v1 state migrates losslessly in memory. A non-matching `expectedRevision`
is rejected rather than overwriting.

## 3. Human-authority split

**Decision.** The MCP surface can prepare, list, and request decisions, but only
the trusted local CLI can complete one.

**Why.** An agent host is a conversational surface with a model behind it. Verbs
like "sent", "submitted", "approved", and "applied" carry real-world
consequences that a language model must not be able to self-attest. Splitting
authority makes honesty structural rather than a prompt-level promise.

**Evidence.**

- `src/authority.js` defines `TRUSTED_DECISION_ACTIONS` — 13 actions across
  proof, artifact, contact, story, debrief, outreach, and application types —
  and a matching `ACTIONS_BY_TYPE` table. A decision binds to an exact entity
  `id`, integer `revision`, and lowercase SHA-256 content hash; a mismatch is a
  typed `stale_revision` or `content_hash_mismatch` that persists nothing.
- The content hash is recomputed from canonical content on every `list` and
  every `decide`, so any edit invalidates a previously listed hash.
- `src/mcp.js` exposes only non-authoritative handoff tools
  (`list_decision_handoffs`, `create_decision_handoff`); the CLI verbs live
  outside `tools/list`.
- `src/authority.js` records that every trusted decision is committed
  atomically under `PLUGIN_DATA` with an audit entry naming the trusted-local
  human actor.

**History and current behavior.** `CRITIQUE_3.md` (iteration 3, 2026-08-28)
strengthened B28 after finding that interview-story grounding used normalized
*substring inclusion* rather than equality against complete owned proof wording.
The product was corrected to normalized equality plus a verbatim `fieldEvidence`
quote, and the reviewer recorded a test-defect correction for the restart
field-targeting case. The strengthened behavior — partial text is never marked
grounded — is current. Details are in [Authority](systems--authority).

## 4. Deterministic, evidence-grounded scoring

**Decision.** Fit scoring is a deterministic, offline, seven-dimension
computation that reports `unknown`/`insufficient_evidence` rather than guessing.

**Why.** A score that changes run to run, or that invents missing evidence,
cannot be reviewed or trusted. Determinism makes scores reproducible and makes
"insufficient evidence" a first-class, honest outcome.

**Evidence — `src/scoring.js`:**

- Emits the `jobos.fit-score.v1` contract in deterministic-degraded mode with
  `provider: null`.
- Seven weighted dimensions totalling 100: `roleFit` 28, `domainFit` 18,
  `seniority` 14, `locationWorkModel` 12, `compensation` 8, `missionInterest`
  14, `networkAccess` 6.
- Every dimension carries both a weight and a human-readable reason.
- `scoreStatus` follows JobOS semantics: `scored`, `review_required`, or
  `insufficient_evidence`.

**Current behavior.** Scoring runs fully offline from the stored profile and
job. Eligibility constraints fail closed, and missing evidence surfaces as
`insufficient_evidence` rather than a fabricated number. See
[Fit scoring](features--fit-scoring).

## 5. Generated thin adapters

**Decision.** `compat/install-pins.json` is the single source for the reviewed
trio. Every host install surface is generated from it and contains references
only — never product bytes, policy, or business logic.

**Why.** Every host installs plugins differently. Hand-maintained per-host
copies would turn N install channels into N sources of truth. Generating them
from one pins file keeps the canonical plugin authoritative.

**Evidence.**

- `compat/install-pins.json` pins the trio — jobsss, people-finder,
  contact-brief — at exact 40-character commits.
- `scripts/build-install-surfaces.mjs` generates the surfaces and enforces the
  installers' constraints (`REF_RE = /^[0-9a-f]{40}$/`, repo and name shapes).
  `--check` fails on drift; `--refresh` advances the pinned trio to each repo's
  default-branch head.
- Generated outputs include `compat/hermes/find-people.pack.yaml` and
  `.agents/plugins/marketplace.json`.
- `src/compat-probe.js` probes one client in isolated temporary configuration
  (temporary `HOME`/`XDG` plus per-client overrides) and prints `verified` or
  `unverified`. Real client profiles are never read or written.

**Current behavior.** `AGENTS.md` states the invariant plainly: client-specific
packaging "is never a source of truth; `compat/` holds only thin
adapters/probes that reference the canonical skill and runtime." The mirror
directories `agent-plugin/` and `codex-pack/` are byte-for-byte copies and are
not edited by hand. See
[Client compatibility and install surfaces](systems--compat-and-install-surfaces).

## 6. Truthful verified / unverified labels

**Decision.** "Verified" is claimed only after real execution proves it.
Everything else carries an explicit `unverified` label — no implied partial
credit.

**Why.** A compatibility matrix that over-claims is worse than no matrix: it
tells a user a host works when it was never launched. The plugin therefore
separates "the binary is present" (an availability observation) from "a real
isolated launch observed the runtime and its tools" (verification).

**Evidence — `compat/matrix.json`:**

- Clients: `hermes` is `verified` ("real isolated launch: `hermes mcp test
  jobsss` connected to the bundled runtime in a temporary `HERMES_HOME` and
  discovered its tools"). `pi`, `omp`, `codex`, and `claude` are `unverified`,
  each with a written reason. Codex's note says registration was accepted but a
  live tool exchange could not be proven without provider authentication;
  Claude's says the executable is absent on this host.
- Targets: `linux-x64` is `verified`; `current-host` is `built`;
  `linux-arm64`, `darwin-x64`, `darwin-arm64`, and `win-x64` are `unverified`
  with structural-only notes.
- `versionPolicy` states that client version strings "are last-observed
  availability notes, never integration proof; only a real isolated launch sets
  verified."

**Historical versus current.** `PRODUCTIZATION_REVIEW.md` and
`RELEASE_REPORT.md` explicitly label their retained Hermes/Claude `verified`
rows as historical MCP-connectivity probes only — "not canonical skill loading,
a state-changing agent-host journey, or native Agent Plugins package loading."
The current labels are the ones in `compat/matrix.json`, not the report prose.

## 7. Pinned, deterministic release design

**Decision.** Release artifacts are built from checksum-pinned official inputs
through one packaging implementation, are byte-identical across repeated builds,
and are labeled `verified` only on a matching host.

**Why.** A "standalone release" that cannot be reproduced or that silently
embeds unpinned bytes is not evidence. Determinism lets a reviewer re-run the
build and get the same bytes; independent validators let a reviewer inspect the
container without trusting the product's own code.

**Evidence.**

- `src/packaging.js` is the single packaging implementation ("Single source of
  truth for the executable containers"). All ELF/Mach-O/PE mutation goes through
  the pinned Node-supported SEA injector `postject` — no custom Mach-O or PE
  rewriter.
- `src/packaging.lock.json` pins official Node v22.22.3 archives and
  executables for darwin-x64, darwin-arm64, and win-x64, postject
  `1.0.0-alpha.6`, and the build/test-only independent native-format validators
  pefile 2024.8.26, macholib 1.16.3, and altgraph 0.17.4. The release CLI
  accepts `--node-binary` only for a checksum-matching official executable.
- `src/sea-build.js` builds a deterministic CommonJS bundle of the ESM runtime
  and embeds it, so repeated builds on the same host are byte-identical.
- `evidence/native-validation.json` is the canonical native evidence, regenerated
  with `JOBSSS_NATIVE_CACHE=<empty external dir> ./bin/jobsss evidence --out
  <abs>`. Frozen B67 requires two fresh processes with separate empty caches to
  emit byte-identical JSON matching the committed artifact.
- Signed `node.exe` is staged unsigned (the Security certificate-table directory
  is zeroed in a private copy) and must be re-signed on a matching Windows host.

**Evidence currency.** `AGENTS.md` states the rule: any change to runtime bytes
(`bin/`, `src/`, or the `plugin.json` version) invalidates
`evidence/native-validation.json`; it must be regenerated and the SHA-256 cited
in `RELEASE_REPORT.md` and `PRODUCTIZATION_REVIEW.md` updated. A stale artifact
fails B67 rather than being silently accepted. As of this wiki snapshot the
committed artifact hashes to
`ea66757c542bcc929c8435d587684b7aa9b56982171ca904d51274a769801754`, and both
reports cite that same value.

**History.** Native packaging (B48–B60) landed 2026-09-03; evidence gaps were
corrected across B61–B64 (`CRITIQUE_4.md`, final PASS) and B65–B70. Each round
extended the bar without weakening earlier gates. Darwin and Windows cross-built
targets remain `unverified` at runtime until exercised on matching hosts; on
Linux only `linux-x64` is `verified`. See
[Packaging and release](systems--packaging-and-release).

## Source files

Repository root: `/home/pb_logani/projects/Jobsss plugins/jobsss`

| Path | Why it matters here |
| --- | --- |
| `NOTICE` | Names the JobOS modules whose behavior was ported. |
| `AGENTS.md` | The invariants that encode decisions 1, 2, 5, and 7. |
| `BENCHMARK.md` | The frozen Gate 0 bar, including the standalone launch contract and native-label rules. |
| `src/mcp.js` | Tool surface; handoff-only human-authority tools. |
| `src/authority.js` | The 13 trusted decision actions and the id+revision+contentHash binding. |
| `src/scoring.js` | The deterministic seven-dimension `jobos.fit-score.v1` contract. |
| `src/store.js` | Single-root versioned persistence, migration, locking, projections. |
| `src/packaging.js`, `src/packaging.lock.json`, `src/sea-build.js` | Pinned, deterministic release design. |
| `src/compat-probe.js` | Isolated client probes behind the verified/unverified labels. |
| `compat/install-pins.json`, `scripts/build-install-surfaces.mjs` | Single source and generator for the thin install surfaces. |
| `compat/matrix.json` | The current verified/unverified labels. |
| `evidence/native-validation.json` | Canonical native evidence under the currency rule. |

## Related pages

- [Background index](background)
- [Sourcing mission](background--sourcing-mission)
- [Resume rebuild](background--resume-rebuild)
- [Authority](systems--authority)
- [Persistence](systems--persistence)
- [Packaging and release](systems--packaging-and-release)
- [Client compatibility and install surfaces](systems--compat-and-install-surfaces)
- [Fit scoring](features--fit-scoring)
- [Cleanup opportunities](cleanup-opportunities)
