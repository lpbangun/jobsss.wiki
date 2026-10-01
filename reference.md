# Reference index
Active contributors: Logani Bangun

## Purpose

This is the navigation page for the JobSSS reference section. These pages are lookup material: the exact command and environment surface, the canonical data shapes that survive a restart, and the full dependency story. They answer "what is the precise knob/field/input?" rather than "how does the journey feel?" — that lives in [Features](features), and the internals of each subsystem live in [Systems](systems).

Everything documented here was verified against the code. Environment variables exist only if `src/` reads them, and every entity field traces to the module that writes it.

## Reference pages

| Page | What it covers |
| --- | --- |
| [Configuration](reference--configuration) | The `bin/jobsss` CLI commands and flags, every code-confirmed environment variable, `mcp.json` manifest substitution, the `PLUGIN_DATA` folder layout, and what the source runtime needs versus the standalone release binary. |
| [Data models](reference--data-models) | The schema-2 canonical `store.json`: all entity collections, their relationships, revision and evidence-freshness semantics, and the stable portable packet/outcome/bulk-input contracts. |
| [Dependencies](reference--dependencies) | The zero-npm-dependency runtime, Node 22+ source-mode requirements, the Chrome/Edge resume-PDF adapter, build/test-only pinned inputs (python validators, postject, official Node executables), and why companion plugins are not dependencies. |

## Key abstractions

| Path or abstraction | Role |
| --- | --- |
| `bin/jobsss` | Bundled launcher; the single CLI entry point for both source mode and the standalone release. |
| `src/cli.js` | Command dispatch shared by the source launcher and the SEA release binary (`runCli`). |
| `plugin.json` | Agent Plugins 1.0.0 plugin metadata (name `jobsss`, version, MIT license, keywords). |
| `mcp.json` | Agent Plugins 1.0.0 MCP manifest; declares the stdio server and the `${PLUGIN_DATA}` substitution the host performs. |
| `PLUGIN_DATA` | The host-provided directory; the only root for durable state, projections, and rendered documents. |
| `src/store.js` | Canonical versioned store (schema 2), locking, migration, and the commit transaction. |
| `contracts/` | Host-neutral JSON schemas for the portable packet, outcome record, and bulk input. |
| `src/packaging.lock.json` | Pins the postject injector and the official Node executables used by build/test only. |
| `compat/install-pins.json` | Pins the reviewed companion-plugin trio at exact 40-character commits. |

## Where adjacent detail lives

| Question | Page |
| --- | --- |
| What does each MCP tool do? | [MCP server](systems--mcp-server) |
| How do commits, locking, and projections work mechanically? | [Persistence](systems--persistence) |
| How are the portable contracts validated and consumed? | [Contracts](systems--contracts) |
| How do human-only decisions bind through the trusted CLI? | [Authority](systems--authority) |
| How are release binaries built and labeled? | [Packaging and release](systems--packaging-and-release) |
| How is the plugin installed on each client? | [Client compatibility and install surfaces](systems--compat-and-install-surfaces) |
| Project counts, tool totals, and other figures | [By the numbers](by-the-numbers) |

## Key source files

| Path | Why it matters here |
| --- | --- |
| `src/cli.js` | The authoritative CLI surface (help text, flags, command routing). |
| `src/mcp.js` | MCP stdio server, tool advertisement, and `--data`/`PLUGIN_DATA` resolution. |
| `src/store.js` | Store schema version, collections, revision semantics. |
| `src/p3-contracts.js` | Portable contract validators and stable error codes. |
| `package.json` | Runtime requirements (`engines.node >=22`), zero dependencies, shipped files. |

## Related pages

- [Overview](overview)
- [Architecture](overview--architecture)
- [Getting started](overview--getting-started)
- [Glossary](overview--glossary)
