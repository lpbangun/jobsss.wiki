# JobSSS

JobSSS is a standalone Agent Plugin that gives an AI agent host a local, evidence-grounded job-search workspace. It ships one skill (`skills/jobsss/SKILL.md`) and one bundled MCP runtime (`bin/jobsss`), exposes 61 tools over stdio JSON-RPC, and keeps every piece of durable state under a single host-provided data directory (`PLUGIN_DATA`). It has zero npm dependencies, needs no API key, and runs its core journey fully offline.

The plugin covers the whole job-search loop locally: build a profile from a resume with human-verified proof points, take jobs in from text, files, public URLs, and public ATS boards, score fit deterministically across seven weighted dimensions, run a pursuit pipeline, write tailored resumes and cover letters, map your network and draft outreach (never sent), prepare interview stories, and hand every authoritative decision to a human on a trusted local CLI.

## Who uses it

- **Agent hosts** — Hermes, Claude Code, and Codex load the skill and call the MCP server. Hermes and the generated Codex pack are verified integration surfaces; see [Client compatibility](https://github.com/OWNER/jobsss/blob/main/compat/README.md) and `compat/matrix.json`.
- **Job seekers** — the human operator who owns the data directory, verifies proof points, approves artifacts, and completes decisions on `./bin/jobsss decide`.
- **Companion plugins** — people-finder and contact-brief are separate, optional plugins installed from the same generated pack; their output reaches JobSSS only as host-supplied input.

## What makes it different

Three rules carry the design, and every page in this wiki traces back to them:

1. **Honesty is structural.** The plugin cannot send, submit, approve, attest, or schedule. Those verbs are absent from the MCP surface by a frozen blocked catalog, and human decisions bind to an exact `id` + `revision` + `contentHash` on the trusted CLI (`src/authority.js`). See [Human authority](systems--authority).
2. **Evidence over invention.** Claims trace to owned proof or cited public sources. Scores report `unknown` when evidence is missing rather than guessing; eligibility fails closed. See [Fit scoring](features--fit-scoring) and [Security](security).
3. **Labeled truth.** "Verified" means proven by real execution; everything else carries an explicit `unverified` label, from client integrations to cross-built release binaries. See [Packaging and release](systems--packaging-and-release).

## Quick links

| Want to… | Go to |
| --- | --- |
| Understand how the pieces fit together | [Architecture](overview--architecture) |
| Install and run it | [Getting started](overview--getting-started) |
| Read the tool surface end to end | [MCP tool reference](api--tool-reference) |
| Follow the user-facing journey | [Profile and proof](features--profile-and-proof) → [Job intake](features--job-intake) → [Fit scoring](features--fit-scoring) → [Materials](features--application-materials) |
| Work on the codebase | [How to contribute](how-to-contribute) |
| Check the numbers | [By the numbers](by-the-numbers) |

## Repository at a glance

| Path | What it is |
| --- | --- |
| `plugin.json`, `mcp.json` | Agent Plugins 1.0.0 manifests; the repository root is the canonical plugin |
| `bin/jobsss` | bundled launcher; source mode needs Node 22+, release mode needs nothing on `PATH` |
| `src/` | the runtime: MCP server, domain layer, scoring, discovery, documents, store, packaging |
| `skills/jobsss/` | the skill and its references (journey, handoffs, resume workflow, client compatibility) |
| `contracts/` | host-neutral packet, outcome, and bulk-input JSON schemas |
| `compat/` | thin client adapters and the compatibility matrix, generated from `compat/install-pins.json` |
| `agent-plugin/`, `codex-pack/` | generated install surfaces; byte-for-byte mirrors, never a second source of truth |
| `tests/` | reviewer-owned acceptance suite plus scoped regression tests (105 tracked files) |
| `BENCHMARK.md` | frozen pass bar, gates B1–B70; see [Background](background--design-decisions) |
| `evidence/` | canonical native-format validation evidence for releases |

The project is solo-maintained and pre-release (`0.1.0`). Its history, from a port of the MIT-licensed JobOS project to a standalone plugin, is in [Lore](lore).
