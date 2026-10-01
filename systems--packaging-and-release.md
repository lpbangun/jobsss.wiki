# Packaging and release

Active contributors: Logani Bangun

## Purpose

`./bin/jobsss release` builds a standalone native executable that runs the
bundled runtime over stdio MCP with no `node` and no `jobos` on `PATH`. The
build is deterministic, accepts only checksum-pinned inputs, and labels each
target by how it was proven, never by how it was declared. The same pipeline
produces the native-format evidence that backs those labels.

## Key abstractions

| Abstraction | Path |
| --- | --- |
| Release builder (CLI dispatch, manifest) | `src/release.js` |
| SEA bundle, blob, standalone launcher | `src/sea-build.js` |
| Native-format definitions and pinned injection | `src/packaging.js` |
| Pinned inputs (postject, official Node, validators) | `src/packaging.lock.json` |
| Evidence orchestration | `src/evidence.js` |
| Independent structural validator | `scripts/native-validator.py` |
| Reproduced evidence artifact | `evidence/native-validation.json` |

## How it works

`releaseCommand` resolves the target from `TARGETS` in `src/packaging.js`:
`linux-x64`, `linux-arm64` (ELF), `darwin-x64`, `darwin-arm64` (Mach-O),
`win-x64` (PE32+). The `current-host` alias resolves to the host-matching
definition and the host's own Node binary; any other target needs
`--node-binary`. The base executable is read, checked for format and
architecture with `identifyExecutable`, and compared against the locked
`executableSha256` from `officialNodePin(targetId)`. A mismatch throws a
`checksum/sha256 mismatch` error before blob generation, so a build from an
unpinned base refuses to proceed.

`generateSeaBlob` writes the deterministic CommonJS bundle from the `MODULES`
list, then runs `node --experimental-sea-config` under the gitignored scratch
directory `SEA_BUILD_REL` (`.tmp/jobsss-productization/sea-build`). The config
references the entry by relative name, so the blob does not embed a checkout
path. `injectSeaPayload` validates the container again, classifies any PE
signing/overlay state read-only, then hands a working copy to the pinned
postject driver. The driver injects the blob as `NODE_SEA_BLOB` (ELF PT_NOTE,
Mach-O `NODE_SEA` segment, PE RCDATA) and flips the `NODE_SEA_FUSE` sentinel
from `:0` to `:1`. Identical inputs are memoized, so repeated builds stay
byte-identical. `releaseCommand` then writes `<out>/<id>/` with `bin/`,
`skills/`, `plugin.json`, `mcp.json`, `LICENSE`, `README.md`, and a
content-derived `release-manifest.json` (also copied next to the output root).
The manifest carries no timestamps or absolute paths, so two clean builds
match (gates B30–B32).

`evidenceCommand` runs the cross-target structural checks. It requires an
absolute `JOBSSS_NATIVE_CACHE` outside the repository, downloads the pinned
inputs into it, injects each official Darwin/Windows input through the release
boundary, and calls `scripts/native-validator.py` through `python3`
(`JOBSSS_PYTHON` overrides it). Output is deep-sorted JSON with no wall-clock
or path fields, so two fresh processes with separate empty caches agree
byte-for-byte (B67).

```mermaid
flowchart TD
  A["./bin/jobsss release --out <dir> --target <id>"] --> B["verify pinned input checksum<br/>src/packaging.lock.json, officialNodePin"]
  B --> C["bundle runtime to CommonJS<br/>src/sea-build.js bundleRuntime"]
  C --> D["generate SEA blob<br/>node --experimental-sea-config"]
  D --> E["postject injection<br/>src/packaging.js injectSeaPayload"]
  E --> F["native-format validation<br/>scripts/native-validator.py"]
  F --> G["release-manifest.json<br/>+ evidence/native-validation.json"]
```

Each output tree is written to a caller-supplied absolute `--out` directory;
build scratch lives under the repository scratch directory and the OS temp
cache, never inside the plugin tree.

## Integration points

The release routes the injected binary through the same `src/cli.js` `runCli`
dispatch as the source launcher, so the released runtime behaves like the
checkout. The runtime root is derived at runtime from `process.execPath`, and
the bundle embeds no build, home, or workspace path. `nativeToolCacheDir`
returns `JOBSSS_NATIVE_CACHE` or `<os.tmpdir()>/jobsss-native-gate-cache`, and
`acquirePostject` downloads the pinned tarball there, verifying its SHA-256
before extraction. The build-only postject and the `pefile`/`macholib`/
`altgraph` validators are pinned in the lock, downloaded into that cache, and
never committed; they need `python3` at acceptance time only, never at
runtime. The evidence artifact's SHA-256 is cited in `RELEASE_REPORT.md` and
`PRODUCTIZATION_REVIEW.md`, and any change to `bin/`, `src/`, or the
`plugin.json` version invalidates it (B65, B67, B70). See
[Testing](how-to-contribute--testing) for the gates that enforce this and
[Compat and install surfaces](systems--compat-and-install-surfaces) for how releases
reach each host.

On Windows, signed `node.exe` is staged unsigned: the two Security
certificate-table directory DWORDs are zeroed in a private working copy, and
pinned postject drops the trailing certificate bytes. The released artifact is
unsigned and must be re-signed on a matching Windows host, so `win-x64` stays
`unverified`. A trailing overlay that is not exactly the certificate-table
entry fails before any mutation.

Target truth labels stay honest: `linux-x64` is `verified` (exercised through
stdio MCP under a restricted `PATH`), `current-host` is `built` and exercised
on the build host, and `linux-arm64`, `darwin-x64`, `darwin-arm64`, and
`win-x64` are `unverified` structural validation over genuine official inputs
only. Synthetic fixtures never reach the release CLI; they exercise
`injectSeaPayload` directly in tests.

## Entry points for modification

To add or change a target, edit `TARGETS` in `src/packaging.js` and add the
matching pin to `src/packaging.lock.json`; the lock validator in
`src/evidence.js` (`validateLock`) and the release CLI both consume that one
definition. To change bundle contents, update the `MODULES` list in
`src/sea-build.js`. To change what a release ships, edit the copy block in
`releaseCommand`. After any change to runtime bytes, regenerate the evidence
with the pinned command and update the SHA-256 cited in `RELEASE_REPORT.md`
and `PRODUCTIZATION_REVIEW.md`.

## Key source files

| File | Role |
| --- | --- |
| `src/packaging.js` | `TARGETS`, `targetById`, `readPackagingLock`, `postjectPin`, `officialNodePin`, `verifyPinnedChecksum`, `identifyExecutable`, `nativeToolCacheDir`, `acquirePostject`, `extractTarMember`, `injectSeaPayload`, `peSigningState` |
| `src/sea-build.js` | `SEA_BUILD_REL`, `transformModule`, `bundleRuntime`, `generateSeaBlob`, `nodeBinary`, `hostTargetId`, `buildStandaloneLauncher` |
| `src/release.js` | `releaseCommand`, target resolution, `--node-binary` checksum enforcement, manifest generation |
| `src/packaging.lock.json` | `nodeVersion` (22.22.3), `tool` postject 1.0.0-alpha.6, `officialNode` inputs, `validators` |
| `src/evidence.js` | `evidenceCommand`, `validateLock`, PE/Mach-O assertion helpers, resource-preservation proof |
| `scripts/native-validator.py` | Independent `pefile`/`macholib` inspection emitted as sorted JSON |

Related pages: [Architecture](overview--architecture),
[Testing](how-to-contribute--testing),
[Tooling](how-to-contribute--tooling),
[Dependencies](reference--dependencies),
[Configuration](reference--configuration).
