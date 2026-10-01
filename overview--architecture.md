# Architecture

JobSSS is a single-process, offline-first Node.js application that runs as an MCP stdio server. The host agent loads the skill, calls tools, and never touches state directly; the plugin writes everything under one host-provided data directory. The whole runtime is plain ESM JavaScript with zero npm dependencies (`package.json` declares only `"type": "module"` and Node `>=22`), about 14.4k lines across 26 modules in `src/`.

## The six boundaries

The design holds together through six boundaries, described in `README.md` and enforced by the acceptance suite:

1. **The host never touches state.** It reads `skills/jobsss/SKILL.md` and calls tools; `src/mcp.js` validates JSON-RPC envelopes before dispatch, so the agent cannot reach past the tool contract.
2. **The plugin is self-contained.** One launcher, one MCP server, one domain layer. Nothing is resolved from outside the plugin at runtime; JobOS (the project parts of the code were ported from, per `NOTICE`) is never spawned or imported.
3. **`PLUGIN_DATA` is the only state root.** Durable state, exports, and the audit trail live there; the plugin directory stays read-only and portable.
4. **Network access is one narrow pipe.** Bounded, public-address-only intake of job pages, public ATS boards, and the ohshi.work listing, each gated by a robots.txt policy cache. Everything else is blocked.
5. **Human authority never travels through MCP.** `list_decision_handoffs` and `create_decision_handoff` create non-authoritative markers only; a human completes decisions on `./bin/jobsss decide`.
6. **Companions are separate plugins.** people-finder and contact-brief own discovery and contact evidence; their output reaches JobSSS only as host-supplied input to `record_contact_discovery` and `prepare_applications_batch`.

## Component map

```mermaid
flowchart TB
    Host["Agent host<br/>Hermes · Claude Code · Codex"]
    Skill["skills/jobsss/SKILL.md<br/>+ references/"]
    Launcher["bin/jobsss launcher"]
    MCP["src/mcp.js<br/>61 tools · JSON-RPC 2.0 · redaction"]
    Domain["src/domain.js<br/>entry points + dispatch"]
    Modules["src/workflows.js · src/discovery.js<br/>src/relationships.js · src/composition.js<br/>src/scoring.js · src/documents.js"]
    Store["src/store.js<br/>versioned store · atomic writes · lock"]
    Data["PLUGIN_DATA/<br/>store.json · projections/ · payloads"]
    CLI["./bin/jobsss decide<br/>human-only authority"]
    Authority["src/authority.js<br/>13 trusted actions"]

    Host -->|"loads"| Skill
    Host -->|"MCP tool calls"| MCP
    Launcher --> MCP
    Skill -.->|"routes intents"| MCP
    MCP --> Domain
    Domain --> Modules
    Modules --> Store
    Store -->|"persists"| Data
    CLI --> Authority
    Authority -->|"records human decisions"| Data
    MCP -.->|"non-authoritative handoff markers"| CLI
```

The `decide` CLI is deliberately outside the MCP path: it reads the same store but is the only surface that can apply human decisions, bound to the exact entity `id`, `revision`, and content hash (`src/authority.js`). See [Authority](systems--authority).

## Request lifecycle

A tool call takes one path through the runtime, no matter which tool:

```mermaid
sequenceDiagram
    participant Host as Agent host
    participant MCP as src/mcp.js
    participant Layer as Domain layer (src/domain.js)
    participant Store as src/store.js
    participant Data as PLUGIN_DATA

    Host->>MCP: tools/call (JSON-RPC 2.0)
    MCP->>MCP: validate envelope, redact secrets
    MCP->>Layer: dispatch to handler with dataDir + args
    Layer->>Store: mutate within commitStore(expectedRevision)
    Store->>Data: atomic write store.json + projections
    Layer-->>MCP: typed result or typed error
    MCP-->>Host: tool result (isError for business failures)
```

Two details are worth noticing. First, mutations run under an optimistic-concurrency lock with `expectedRevision` checks, so stale callers persist nothing (`commitStore` in `src/store.js`). Second, every response passes through `redactSecrets` in `src/store.js` before it leaves the process, so secrets never reach the wire even by accident.

## The end-to-end journey

```mermaid
flowchart LR
    P["Profile + proof candidates"] --> I["Job intake<br/>text · file · URL · ATS board"]
    I --> S["Fit score<br/>7 weighted dimensions"]
    S --> U["Pursue<br/>pipeline · tasks"]
    U --> M["Materials<br/>resume · cover letter · answers"]
    M --> N["Network drafts<br/>research · map · outreach (unsent)"]
    N --> V["Interview prep<br/>stories · gaps"]
    V --> R["Review queue"]
    R --> H["Human decision<br/>bin/jobsss decide"]
```

Each stage is a feature page in this wiki: [Profile and proof](features--profile-and-proof), [Job intake](features--job-intake), [Fit scoring](features--fit-scoring), [Materials](features--application-materials), [Pipeline and review](features--pipeline-and-review), [Networking](features--networking-and-outreach), [Interview prep](features--interview-preparation).

## State layout

All durable state lives under `PLUGIN_DATA`, created or migrated by the `start` tool (`src/domain.js`):

```text
PLUGIN_DATA/
├── store.json                      canonical versioned state (schemaVersion 2)
├── jobsss.lock                     per-directory mutation lock
├── projections/                    read-only mirrors, regenerated on every commit
│   ├── profiles.json  jobs.json  searches.json  applications.json
│   ├── review.json  tasks.json  contacts.json  network.json
│   ├── interviews.json  state.json
│   └── audit.md                   human-readable audit trail
└── … job, document, and profile payloads (including exported PDFs)
```

The store is canonical; projections are derived. Markdown trackers (`profile.md`, `tracker.md`, `applications/<jobId>/application.md`) are regenerated deterministically by `src/projection.js` while human-only state is preserved across regeneration. Details in [Persistence](systems--persistence) and [Data models](reference--data-models).

## The two renderers

Resume PDFs and other material PDFs take deliberately different paths (`src/resume-browser.js` and `src/documents.js`):

- **Resume PDF** — rendered as HTML and printed by a detected local Chrome/Edge executable, from a local file only. Letter printable width is measured in the browser before printing; the result must be one searchable page, and `doctor.resumeRenderer` reports the capability. A missing browser fails with `resume_renderer_unavailable`; the native renderer cannot silently substitute.
- **Other materials** (cover letters, notes) — a dependency-free native PDF writer in `src/documents.js` with 44pt Letter margins and pagination.

See [Rendering and documents](systems--rendering-and-documents) for the pipeline that feeds both.

## Why it looks like this

The architecture is the product of a port from JobOS (an MIT-licensed job-search agent runtime) into a standalone plugin, followed by several hardening rounds under a frozen acceptance bar. The reasoning is documented in [Design decisions](background--design-decisions), and the timeline is in [Lore](lore).
