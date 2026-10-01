# Systems
Active contributors: Logani Bangun

## Purpose

JobSSS is built from small local systems with separate responsibilities. Together they provide a standalone Agent Plugin: the host starts one stdio MCP process, the process reads and commits state under `PLUGIN_DATA`, and only the trusted local CLI can record human decisions.

This section describes the internal building blocks rather than user workflows. For the component map and data-directory layout, see [Architecture](overview--architecture).

## Directory and key abstractions

| Path or abstraction | Role |
| --- | --- |
| `bin/jobsss` | Node launcher for every source-runtime command. |
| `src/cli.js` | Shared command dispatch for the source launcher and standalone release binary. |
| `src/mcp.js` | Stdio JSON-RPC transport, MCP registry, schema checks, and dispatch. |
| `src/domain.js` | Local job-search operations called by MCP handlers. |
| `src/store.js` | Canonical versioned store, lock, revisions, redaction, and derived-write transaction. |
| `src/projection.js` | Deterministic Markdown workspace projections from committed state. |
| `src/authority.js` | Trusted local `decide` command and decision-handoff handling. |
| `src/packaging.js` | Cross-platform standalone build definitions. |
| `src/contracts.js` | Shared response and error contracts. |
| `compat/` | Generated, thin client installation adapters and probes. |

## How it works

```mermaid
flowchart LR
  H[Agent host] --> M[MCP transport]
  M --> D[Domain operation]
  D --> S[Canonical store transaction]
  S --> P[JSON and Markdown projections]
  D --> M
  M --> H
  C[Trusted local CLI] --> A[Authority decisions]
  A --> S
```

An MCP `tools/call` enters through `src/mcp.js`. After envelope and input validation, its registered handler calls a domain operation. Mutations use `src/store.js`, which locks one data directory, checks the caller's expected revision when provided, writes the canonical store and projections, and returns a redacted result through the transport.

The authority path is intentionally separate. MCP can create and list decision handoffs, but it cannot complete a human decision. The `jobsss decide` CLI route in `src/cli.js` delegates to `src/authority.js`, which records that decision through the same persistent-store layer.

## Systems

### [MCP server](systems--mcp-server)

`src/mcp.js` defines the advertised tool list, maps names to handlers, parses stdio framing, validates JSON-RPC envelopes, and turns domain failures into MCP tool errors. It uses `PLUGIN_DATA` supplied through `--data` or the environment, so no host-specific runtime state is needed.

### [Persistence](systems--persistence)

`src/store.js` owns `store.json`, schema migration, optimistic revision checks, locking, secret redaction, and the coordinated write of derived files. `src/projection.js` turns committed state into deterministic JSON-adjacent Markdown for local review.

### [Authority](systems--authority)

The authority system limits completion of human-only actions to the local `decide` CLI. It keeps MCP from claiming approval, submission, sending, or other external outcomes.

### [Rendering and documents](systems--rendering-and-documents)

The document system creates source-linked local drafts and exports. Resume PDF output requires a locally detected Chrome or Edge executable; it does not substitute a different renderer.

### [Packaging and release](systems--packaging-and-release)

Packaging builds the portable standalone runtime from pinned Node inputs and validates native formats outside the runtime. The release binary and source launcher both route through `runCli`.

### [Contracts](systems--contracts)

Contracts define stable tool results, typed errors, state shapes, and safety boundaries used by the transport and domain layers. The data entities are catalogued in [Data models](reference--data-models).

### [Compatibility and install surfaces](systems--compat-and-install-surfaces)

`compat/` contains generated client-facing metadata and probes. These adapters reference the canonical plugin and runtime; they do not contain an alternate product implementation or runtime dependency.

## Integration points

The plugin manifest in `plugin.json` identifies the product, while `mcp.json` declares its one `jobsss` stdio server. A host gives the server an isolated `PLUGIN_DATA` directory. The transport, persistence layer, authority CLI, document renderer, and release builder all treat that directory as the durable workspace boundary.

Secrets are redacted before canonical or derived state is written and before MCP result text is returned. See [Security](security) for the broader state-isolation and redaction rules, and [Configuration](reference--configuration) for runtime inputs.

## Entry points for modification

Add a user-visible MCP operation by changing the registry and handler map in `src/mcp.js`, then implement the domain operation with the established store transaction pattern. Change durable fields through `src/store.js` and the relevant projection builders so canonical and reviewable views remain synchronized. Do not bypass `src/authority.js` for human-only completion.

## Key source files

| Path | Why it matters |
| --- | --- |
| `src/cli.js` | Common command dispatcher. |
| `src/mcp.js` | MCP transport and tool registry. |
| `src/domain.js` | Job-search operation implementations. |
| `src/store.js` | Versioned durable state and transactions. |
| `src/projection.js` | Deterministic workspace files. |
| `src/authority.js` | Local human-decision boundary. |
| `plugin.json` | Plugin metadata. |
| `mcp.json` | Host MCP launch declaration. |

## Related pages

- [Architecture](overview--architecture)
- [MCP protocol](api)
- [Security](security)
- [Data models](reference--data-models)
