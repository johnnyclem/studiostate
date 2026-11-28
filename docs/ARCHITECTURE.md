# PRD-002 — Architecture
Status: proposed | Version 0.1

![Architecture](diagrams/architecture.svg)

## Components
Desktop macOS Swift/CoreMIDI client; local CLI; future mobile and NeonLink clients. Portable core owns inventory, immutable commit graph, diff and restore planner. Object store uses SHA-256 content identity; metadata index can be rebuilt. Adapter SDK handles MIDI/SysEx, USB, OSC, filesystem, DAW and manual captures. Headless Linux service is later.

## Repository design
Commit contains parents, canonical manifest hash, message, author/time; refs point to commit IDs. Content hash covers canonical bytes, not mutable timestamps outside the object. Store blobs by digest, atomically commit objects before updating refs; crash recovery and integrity checks. Branch switch changes desired state only. Keep observed state separate. A future remote syncs objects and refs without silently overwriting divergent history. Treat large sample/DAW assets as streaming objects. Garbage collection must preserve all reachable and pinned objects; preview deletion.

## Adapter interface
`discover`, `identify`, `capabilities`, `capture`, `normalize`, `diff`, `plan`, `apply`, `verify`, `recover`. All operations report typed unsupported/unknown/error outcomes, exact scope and evidence. Read operations must be audited for side effects. Device identity uses stable local binding, serial when safely exposed, and user confirmation when ambiguous. No arbitrary scripts from lockfiles. Device-specific SysEx validation and rate limits. Adapter schema/version recorded with artifacts.

## Trust boundaries
Local project data, untrusted imported manifests, hardware transport, third-party adapters, future remote. Strict parsing, bounded payloads, path traversal rejection, least privilege, explicit approvals and journaled writes. No credentials in manifests. No cloud by default. Capture includes only explicitly selected folders/devices; avoid exporting private recordings unintentionally.

## CLI proposal
```
studio init
studio discover
studio status
studio capture
studio commit "Album session"
studio branch ambient-experiment
studio diff main
studio plan album-master
studio apply album-master
```
Commands are proposed, not implemented. Apply requires explicit confirmed plan and fresh preconditions.
