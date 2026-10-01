# Development workflow
Active contributors: Logani Bangun

## Purpose

This page describes the smallest safe cycle for changing JobSSS: pick a branch, edit the canonical file, regenerate anything generated from it, run the focused acceptance checks, and stop. The repository has no build step, no transpiler, and no npm dependencies, so the loop is short. The risk is not compilation; it is editing a file that something else owns.

## The cycle

```mermaid
flowchart TD
  A["git status: know the worktree<br/>you are entering"] --> B["edit the canonical file<br/>src/, bin/, skills/, scripts/"]
  B --> C{"did a generated<br/>surface mirror it?"}
  C -->|yes| D["run the owning<br/>scripts/build-*.mjs"]
  C -->|no| E["run the focused<br/>acceptance command"]
  D --> E
  E --> F{"runtime bytes<br/>changed?"}
  F -->|yes| G["regenerate evidence/native-validation.json<br/>and update the cited SHA-256"]
  F -->|no| H["report commands and outcome"]
  G --> H
```

## Branch and worktree discipline

Create a branch for the change; the current checkout is shared, and other work may sit uncommitted in it.

```bash
git status --short --branch
```

- Read the status output before you edit. If files you did not touch are already modified, leave them alone. Never run `git stash`, `git checkout -- <path>`, `git restore`, or `git reset --hard` over a dirty path: those operations discard someone else's uncommitted work and are not reversible.
- Do not commit or push as part of an implementation task unless you were asked to. A change is complete when it is correct in the working tree and verified; publication is a human decision. Push is especially off-limits, since it publishes bytes that are hard to retract.
- Keep the diff to one concern. Reviewers of this repository read diffs against frozen gates, and a mixed diff makes it impossible to tell which change broke a gate.
- Prefer a throwaway data directory for manual runs (`--data` or `PLUGIN_DATA`) rather than any directory you care about.

## Editing rules that tests enforce

- **Canonical over generated.** The repository root is the canonical plugin. `agent-plugin/`, `codex-pack/job-search-stack/`, `.agents/plugins/marketplace.json`, and `compat/hermes/find-people.pack.yaml` are outputs. A fix applied to a generated copy is caught mechanically and will be reverted by the next build.
- **Frozen files stay frozen.** `BENCHMARK.md`, `docs/BENCHMARK-*.md`, `tests/jobsss-*.test.mjs`, and `evaluation/` are reviewer-owned. Do not edit, skip, or relax them. See [Testing](how-to-contribute--testing).
- **State goes through the store.** Mutations run through the transaction in `src/store.js` (`commitStore`), which takes the lock, checks `expectedRevision`, writes `store.json` atomically, and regenerates projections. Do not add a second write path or a second writable root.
- **Match the established shape.** New domain entry points take `dataDir` first and throw typed errors (`error(code, message)` in `src/domain.js`). See [Patterns and conventions](how-to-contribute--patterns-and-conventions) for the frozen catalogs and the honesty vocabulary that must not be renamed.

## Generated-surface workflow

Each generated surface has exactly one owner script. Run the script, never the file.

| Surface | Owner script |
| --- | --- |
| `agent-plugin/` | `node scripts/build-agent-plugin.mjs` |
| `.agents/plugins/marketplace.json`, `compat/hermes/find-people.pack.yaml` | `node scripts/build-install-surfaces.mjs` |
| `codex-pack/job-search-stack/` | `node scripts/build-codex-pack.mjs` |

Rules that apply to all three:

- **`--check` before you finish.** `node scripts/build-agent-plugin.mjs --check`, `node scripts/build-install-surfaces.mjs --check`, and `node scripts/build-codex-pack.mjs --check` report drift and exit non-zero without writing. CI runs all three on Linux and Windows, so a stale surface fails the pull request.
- **Rebuild before checking.** A build is required after any change to `bin/`, `src/`, `skills/jobsss/`, `plugin.json`, `mcp.json`, or `package.json`, because the surfaces mirror those bytes.
- **`build-install-surfaces.mjs` is the only path to the pins.** `compat/install-pins.json` is the single source for the reviewed trio; every host surface is generated from it. Pins are exact 40-character commits; tags and branch names are rejected by the generator and by installers.
- **Advancing pins is deliberate.** `--refresh` resolves each pinned repository's default-branch head with `git ls-remote`, rewrites `compat/install-pins.json`, and rewrites every surface. Treat it as one reviewed trio advance — run it, review the diff and the changed refs, then re-run the acceptance checks before committing. Never refresh as a side effect of an unrelated change.
- **`build-codex-pack.mjs` needs the companion checkouts for a build.** The non-`--check` path requires `--people-finder <dir>` / `--contact-brief <dir>` (or the `PEOPLE_FINDER_SOURCE` / `CONTACT_BRIEF_SOURCE` environment variables), verifies each checkout's `git rev-parse HEAD` against its pin, and refuses to build on a mismatch. The `--check` path needs neither.

## Runtime bytes and evidence currency

`evidence/native-validation.json` is the canonical native-format evidence for releases. It is coupled to the runtime bytes:

- Any change to `bin/`, `src/`, or the `plugin.json` version invalidates it.
- Regenerate it with the pinned command from `AGENTS.md`:

```bash
JOBSSS_NATIVE_CACHE=<empty external dir> ./bin/jobsss evidence --out "$(pwd)/evidence/native-validation.json"
```

- `JOBSSS_NATIVE_CACHE` must be an absolute directory outside the repository. `src/evidence.js` refuses a relative path and refuses any path inside the plugin tree. The command downloads only the checksum-pinned inputs from `src/packaging.lock.json` into that cache and never writes into the plugin tree.
- Gate B67 requires two fresh processes with separate empty caches to emit byte-identical JSON matching the committed artifact, and gate B70 requires `RELEASE_REPORT.md` and `PRODUCTIZATION_REVIEW.md` to cite the artifact's real SHA-256. Update both citations in the same change.
- Never delete the artifact or weaken B67 to make a run pass. A stale artifact failing is the intended behavior.

## Key source files

| Path | Role |
| --- | --- |
| `AGENTS.md` | Authoritative commands, paths, and invariants for this cycle. |
| `src/cli.js` | Dispatch for every CLI subcommand, shared by the source launcher and the release binary. |
| `src/store.js` | `commitStore`, locking, `expectedRevision`, atomic writes, projection regeneration, redaction. |
| `src/domain.js` | `mutate` helper and the typed-error convention for domain operations. |
| `scripts/build-agent-plugin.mjs` | `agent-plugin/` mirror and `--check` drift report. |
| `scripts/build-install-surfaces.mjs` | Pin validation, surface rendering, `--check`, and `--refresh`. |
| `scripts/build-codex-pack.mjs` | Codex aggregate pack, pinned-checkout enforcement, provenance inventory, `--check`. |
| `src/evidence.js` | `evidenceCommand`, lock validation, and the external-cache requirement. |
| `evidence/native-validation.json` | The artifact whose hash the release reports must cite. |
| `RELEASE_REPORT.md`, `PRODUCTIZATION_REVIEW.md` | The two reports that cite the artifact hash (B70). |

Related pages: [Testing](how-to-contribute--testing), [Debugging](how-to-contribute--debugging), [Tooling](how-to-contribute--tooling), [Patterns and conventions](how-to-contribute--patterns-and-conventions), [Packaging and release](systems--packaging-and-release), [Compat and install surfaces](systems--compat-and-install-surfaces).
