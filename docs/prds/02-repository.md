# SS-02 — Repository, version graph and studio.lock
Status: proposed | Owner: core | M0

## Model
Repository UUID; project UUID; working observed state; desired checkout; immutable manifest; commit with parent IDs, manifest hash, message, timestamp and author; mutable refs with compare-and-swap; tags; capture events; save associations. Separate observations from desired state. Blob SHA-256 over bytes; canonical manifest encoding specified and versioned (YAML interchange is not canonical hashing). Identical normalized content reuses objects; distinct save associations may point to the same snapshot. Capture timestamps/provenance must not defeat semantic deduplication.

## Requirements
REP-01 MUST atomically write/verify objects before publishing commit or ref; journal recovery; reject dangling refs. Immutable objects never overwritten. Stream large samples/files, enforce quotas.
REP-02 MUST support branch, tag, checkout (desired only), ancestry and selective merge. Three-way semantic conflicts surfaced; opaque binaries require explicit choice. No implicit hardware write.
REP-03 MUST retain pinned/named snapshots, project-embedded references and reachable dependencies. Automatic history retention configurable; default conservative until external references can be tracked. GC dry run and explicit deletion; avoid pruning unknown external roots.
REP-04 MUST store versioned studio.lock manifest: studio/project IDs, devices, exact known firmware, patches, artifacts, plugins, routing, transport, DAW project references and manual records. Each field has scope/evidence/time/adapter version. Full digests required in production. Unknown is distinct from absent.
REP-05 MUST export portable archive with manifest and allowed assets, missing/restricted asset report, hash validation and migration. Never include secrets or redistribute restricted binaries.
REP-06 CLI proposal: studio init, discover, status, capture, commit, branch, diff, plan, apply, tag, export, doctor. Apply requires explicit approved plan; checkout does not apply.
## Acceptance
Golden canonical hashes across platforms; duplicate bytes stored once; separate save associations retained; crash at each write stage leaves last valid graph; stale ref conflict; branch isolation; merge conflict; reachable/pinned GC protection; corrupt archive rejection; missing object reported. See [lockfile](../../spec/LOCKFILE.md).
