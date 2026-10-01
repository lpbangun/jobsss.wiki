# MCP server
Active contributors: Logani Bangun

## Purpose

`src/mcp.js` implements JobSSS's one stdio JSON-RPC 2.0 server. It advertises local job-search operations, validates protocol input before dispatch, and keeps business failures visible to the model as tool results instead of mislabeling them as transport failures.

The file header attributes the transport and lifecycle concepts to JobOS `src/mcp.js`; this implementation is standalone and does not import or start JobOS. The declared server is `jobsss` in `mcp.json`.

## Directory and key abstractions

| Path or abstraction | Role |
| --- | --- |
| `src/mcp.js` | Tool registry, validation, framing, dispatch, and result redaction. |
| `src/cli.js` | Routes `jobsss mcp` to `runFromArgv`. |
| `bin/jobsss` | Source launcher that imports `runCli`. |
| `mcp.json` | One stdio declaration: `./bin/jobsss mcp --data ${PLUGIN_DATA}`. |
| `src/store.js` | Supplies `ensureDataDir` and `redactSecrets`. |
| `src/domain.js` | Most registered handler implementations. |

## How it works

```mermaid
sequenceDiagram
  participant Host
  participant Transport as src/mcp.js
  participant Handler
  participant Store
  Host->>Transport: Content-Length frame or JSONL request
  Transport->>Transport: parse and validate JSON-RPC envelope
  Transport->>Handler: validated tools/call arguments
  Handler->>Store: read or commit local state
  Store-->>Handler: value or domain error
  Handler-->>Transport: result
  Transport->>Transport: redactSecrets on result text
  Transport-->>Host: frame in request framing style
```

`TOOLS` contains **61** entries, each built from a name, description, and `inputSchema`. The local schema helpers construct object schemas and common string/profile/job inputs. `HANDLERS` is a frozen name-to-function map. Several names deliberately share implementations: `revise_resume` maps to `domain.tailorResume`; `render_resume` calls `tailorResume` after forcing `format: 'pdf'`; `save_answer` maps to `domain.saveAnswer`; and `list_answers` maps to `domain.answersList`. This makes aliases explicit rather than handling them in the domain layer.

`startMcp` accepts configurable request and header limits, defaulting to 1 MiB (`maxRequestBytes`) and 8 KiB (`maxHeaderBytes`). It reads `Content-Length` frames, while also accepting newline-delimited JSON for compatibility, and sends the response using the request's framing. It pauses input while an active request runs, resumes to process the next frame, and detaches listeners when input ends, errors, or closes. Oversized, malformed, or incomplete framing produces parse error `-32700` and closes the input.

`handleLine` parses JSON before it classifies notifications. A JSON parse failure is `-32700`; an invalid JSON-RPC envelope is `-32600`. Only a valid envelope without `id` is a notification, and it is silent without dispatching a mutation. `params` must be an object or array at envelope level. Method schemas then validate supported methods. Omitted parameters become `{}` for validation, while explicit `null` is rejected as invalid parameters (`-32602`).

`initialize`, `ping`, `tools/list`, and `tools/call` are handled directly. Unknown methods receive `-32601`. A blocked or unknown advertised tool and schema-invalid tool arguments also use `-32602`. In contrast, failures from domain execution return a normal `result` containing `isError: true`; they are not JSON-RPC protocol errors. Both successful `result()` text and tool-error text apply `redactSecrets` from `src/store.js`.

## Integration points

`runFromArgv` obtains the data directory through `parseDataDir`: `--data <dir>`, then `--data=<dir>`, then `PLUGIN_DATA`. It prints an error and exits with status 2 if none is available. `src/cli.js` dispatches its `mcp` subcommand to this function, and `bin/jobsss` dispatches every source command through `runCli`. The release binary also uses `runCli`, so source and release use the same route.

`mcp.json` declares only `type: "stdio"`, command `./bin/jobsss`, and arguments `mcp --data ${PLUGIN_DATA}`. It specifies no environment overrides, working directory, or credentials. The source comments retain the JobOS attribution for framing and launch concepts.

The advertised list is an allowlist: `isAdvertisedTool` checks own properties of `HANDLERS`, and `tools/list` returns `TOOLS`. `tests/jobsss-mcp-compat.test.mjs`, `tests/jobsss-integrity.test.mjs`, and `tests/jobsss-gate0.test.mjs` check required names and ensure blocked, hidden, or extra names do not appear.

## Entry points for modification

Add a tool in `src/mcp.js` by adding one `TOOLS` entry and one `HANDLERS` entry, with an input schema that rejects malformed values before domain dispatch. Keep a tool name absent from both structures when it must not be available through MCP. Change framing or JSON-RPC behavior only with the compatibility and integrity tests in mind.

## Key source files

| Path | Why it matters |
| --- | --- |
| `src/mcp.js` | Complete MCP implementation. |
| `src/cli.js` | `mcp` command route. |
| `bin/jobsss` | Executable source launcher. |
| `mcp.json` | Host launch contract. |
| `src/store.js` | Data-directory safety and redaction. |
| `tests/jobsss-mcp-compat.test.mjs` | Stdio launch and tools-list compatibility checks. |
| `tests/quality-captured-mcp.test.mjs` | End-to-end captured MCP journeys. |
| `tests/jobsss-integrity.test.mjs` | Tool-list and isolation coverage. |

## Related pages

- [MCP protocol](api)
- [Architecture](overview--architecture)
- [Persistence](systems--persistence)
- [Security](security)
