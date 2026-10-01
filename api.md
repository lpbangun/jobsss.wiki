# MCP protocol
Active contributors: Logani Bangun

## Purpose

`src/mcp.js` is JobSSS's only network-facing process: one stdio JSON-RPC 2.0 server that advertises 61 local tools, validates every request before dispatch, and keeps business failures visible to the model as tool results instead of mislabeling them as transport failures. This page documents the wire contract — framing, lifecycle, limits, response semantics, and data-directory configuration — and the error split between protocol faults and domain faults.

The file header attributes transport and lifecycle concepts to JobOS `src/mcp.js`, reimplemented here for the standalone `PLUGIN_DATA` runtime. JobOS is never imported or spawned. `mcp.json` declares one server, `jobsss`, launched as `./bin/jobsss mcp --data ${PLUGIN_DATA}`.

## Directory and key abstractions

| Path or abstraction | Role |
| --- | --- |
| `src/mcp.js` | Full implementation: `TOOLS` registry, `HANDLERS` dispatch map, framing parser, input validation, error mapping, result redaction. |
| `src/cli.js` | Routes the `mcp` subcommand to `runFromArgv`; shared by source and release builds. |
| `bin/jobsss` | Source launcher that imports `runCli`. |
| `mcp.json` | Host launch contract: `type: "stdio"`, command `./bin/jobsss`, args `["mcp", "--data", "${PLUGIN_DATA}"]`. |
| `src/store.js` | Supplies `ensureDataDir` (data-directory confinement) and `redactSecrets` (output scrubbing). |
| `src/domain.js` | Most registered handler implementations. |
| `src/authority.js` | Supplies `listDecisionHandoffs` and `createDecisionHandoff`, the only decision surfaces MCP exposes. |
| `src/composition.js` | Supplies the four host-composition handlers. |
| `src/version.js` | `PRODUCT_VERSION`, reported by `initialize`. |

## How it works

```mermaid
sequenceDiagram
  participant Host
  participant Transport as src/mcp.js
  participant Handler
  participant Store as src/store.js
  Host->>Transport: Content-Length frame or JSONL line
  Transport->>Transport: parse frame, validate JSON-RPC envelope
  Transport->>Transport: validate args against tool inputSchema
  Transport->>Handler: dispatch handler with data directory and arguments
  Handler->>Store: loadStore or commitStore under PLUGIN_DATA
  Store-->>Handler: value or typed domain error
  Handler-->>Transport: result value
  Transport->>Transport: redactSecrets(JSON.stringify(value, null, 2))
  Transport-->>Host: response in the request's framing
```

### Transport and framing

`startMcp` reads stdin and detects frames from the leading bytes. A `Content-Length: <n>\r\n\r\n<body>` frame is the default; a newline-delimited JSON line is accepted for compatibility. The response is sent with the framing style of the request that produced it, so a JSONL caller never receives header frames. Only one request is active at a time: input is paused while a handler runs and resumed for the next frame, which makes request handling serial and ordered per process.

Limits are constructor-settable and default to 1 MiB per request (`maxRequestBytes`) and 8 KiB per header (`maxHeaderBytes`), with the raw input buffer capped at their sum. A header or body over the limit, a negative or missing `Content-Length`, or an oversized buffered chunk raises parse error `-32700` and closes the input. Bytes left in the buffer at end of input raise `-32700` with `Incomplete MCP request`.

### Lifecycle methods

| Method | Behavior |
| --- | --- |
| `initialize` | Returns `protocolVersion: "2024-11-05"`, `serverInfo: { name: "jobsss-bundled", version: PRODUCT_VERSION }`, `capabilities: { tools: {} }`. Reported values are informational; no negotiation changes the runtime. |
| `ping` | Returns an empty result object. |
| `tools/list` | Returns `{ tools: TOOLS }`, each entry `{ name, description, inputSchema }`. A `cursor` parameter validates but there is no pagination: the full list is returned every time. |
| `tools/call` | Requires a string `name`; dispatches through `HANDLERS` after schema validation. |

A request is a notification only when it is a valid JSON-RPC 2.0 envelope without an `id`. Notifications are silent and never dispatch a mutation, whatever their method name. Requests with an `id` always receive exactly one response.

### Validation before dispatch

`isAdvertisedTool` checks own properties of the frozen `HANDLERS` map, so inherited names (`constructor`, `toString`, `hasOwnProperty`) can never be dispatched. `validateToolInput` then enforces the tool's declared `inputSchema`: primitive types, enums, nested array items and object properties, and required keys. Omitted arguments become `{}`; an explicit `null` must satisfy the declared type like any other value, and `arguments` that is `null`, an array, or a non-object is rejected as invalid params. Because validation runs before any domain call, malformed arguments never reach canonical state.

### Response semantics

Success returns `{ content: [{ type: "text", text }] }` where `text` is the pretty-printed JSON value of the handler result, passed through `redactSecrets`. Failure is split two ways:

| Condition | Wire shape | Code |
| --- | --- | --- |
| Body is not valid JSON | `error` | `-32700` |
| Framing or buffer limit exceeded, or an incomplete frame at EOF | `error`, input closed | `-32700` |
| Envelope is not a JSON-RPC 2.0 object, `method` is not a string, `id` has the wrong type, or `params` is neither object nor array | `error` | `-32600` |
| Unknown method | `error` | `-32601` |
| Missing `name`, schema-invalid tool arguments, or a tool that is not advertised | `error` | `-32602` |
| Any other exception escaping a method handler | `error` | `-32000` |
| Domain or business failure from an advertised tool | `result` with `isError: true` | business `code` inside the JSON payload |

A business failure is a normal model-visible tool result, not a JSON-RPC error. Its text is `{"ok":false,"error":{"code":"<code>","message":"<text>"}}`, encoded as JSON so both modern `isError` readers and legacy readers that JSON-parse tool text and look for `.error` observe the same failure. The code is the domain error's `code` when it has one, otherwise `domain_error`. One blocked status is deliberately reworded: a handler raising `external_status_forbidden` returns the fixed message `external_status_forbidden: blocked human-only status is not available to MCP`. Error text is also passed through `redactSecrets`.

### Data-directory configuration

`parseDataDir` resolves the data directory in this order: `--data <dir>`, `--data=<dir>`, then environment `PLUGIN_DATA`. `startMcp` rejects a missing directory, and `runFromArgv` prints `jobsss mcp requires --data <dir> (or PLUGIN_DATA)` to stderr and exits with status 2. The directory is always resolved through `ensureDataDir` in `src/store.js`, which creates it, resolves the real path, and refuses any path equal to or inside the installed plugin directory with `unsafe_data_dir`. Every durable write therefore lands under the host-provided directory and never in the plugin tree.

### Safety boundary

The advertised list is the allowlist. Human-authoritative operations are absent from `TOOLS` and `HANDLERS`, so they cannot be reached by naming them: the frozen human-only catalog and the blocked application-form triple (`submit_application_form`, `inspect_application_form`, `assist_application_form`) are not advertised and return `-32602` when called. `list_decision_handoffs` and `create_decision_handoff` only list and mark non-authoritative handoffs; completing a decision requires the trusted local CLI `./bin/jobsss decide`. The server performs no external send, submission, approval, or attestation, and no tool argument, label, or environment variable changes that.

## Integration points

`bin/jobsss` calls `runCli` in `src/cli.js`, which routes `mcp` to `runFromArgv` in `src/mcp.js`; the release binary built by `src/sea-build.js` uses the same route, so source and release share one contract. `mcp.json` carries only `type`, `command`, and `args` — no `env`, `cwd`, headers, or credentials. The skill in `skills/jobsss/SKILL.md` maps user intents to these tool names, and `tests/jobsss-mcp-compat.test.mjs` launches the real launcher to assert the declared server name, command, and arguments, then checks the journey tools are listed and the blocked names are not.

## Entry points for modification

Add a tool by adding one `TOOLS` entry and one `HANDLERS` entry in `src/mcp.js`, with a schema built from the local `schema()`/`string` helpers that rejects malformed values before dispatch. Keep a name out of both structures when it must not exist on MCP. Change framing, limits, or the error taxonomy only alongside `tests/jobsss-mcp-compat.test.mjs`, `tests/jobsss-integrity.test.mjs`, and `tests/jobsss-closure-tool-errors.test.mjs`. Redaction behavior belongs to `src/store.js`; do not weaken it locally.

## Key source files

| Path | Why it matters |
| --- | --- |
| `src/mcp.js` | Complete MCP implementation: registry, framing, validation, dispatch, error mapping. |
| `src/cli.js` | `mcp` command route shared by source and release builds. |
| `bin/jobsss` | Source launcher named by `mcp.json`. |
| `mcp.json` | Host launch contract. |
| `src/store.js` | Data-directory confinement (`ensureDataDir`) and `redactSecrets`. |
| `src/domain.js` | Handler implementations for most advertised names. |
| `tests/jobsss-mcp-compat.test.mjs` | Stdio launch, tools/list, and blocked-name compatibility. |
| `tests/jobsss-closure-tool-errors.test.mjs` | Protocol-error versus business-error behavior. |

## Related pages

- [MCP server](systems--mcp-server)
- [Tool reference](api--tool-reference)
- [Security](security)
- [Architecture](overview--architecture)
- [Persistence](systems--persistence)
