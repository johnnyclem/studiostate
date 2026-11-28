# PRD-004 — Roadmap and release gates
Status: proposed | Version 0.1

| Release | Scope | Exit evidence |
|---|---|---|
| R0 | Repository engine, format, CLI skeleton | Deterministic hashes, atomic refs, corruption and crash tests |
| R1 | macOS inventory, files, manual records, history/diff | Offline end-to-end workflow, duplicate devices, branch isolation |
| R2 | Validated MIDI/SysEx adapters, plan/apply | Three-device bench demo, no writes in dry-run, readback evidence |
| R3 | Time Machine, selective merge, export | bounded capture, conflicts, portable lockfile, licensing controls |
| R4 | NeonLink, mobile/headless, DAW integrations | capability negotiation, reconnect, no duplicate ownership |
| R5 | Optional remote and firmware tools | security review, permissions, tested recovery per device |

## Test strategy
Host tests for content hashes, canonical encoding, graph traversal, stale refs, deduplication, garbage collection, import limits, path traversal, malformed MIDI and missing objects. Fake adapters simulate disconnection, partial apply and verification mismatch. Bench logs record exact device, revision, adapter version, input hash, transmitted operations and readback. UI tests cover unknown state and explicit approval. No release claims based only on mocked tests.

## Open decisions
Repository engine implementation and canonical serialization; first three actual instruments (FM-1, MPC Sample and others are candidates only); license; name/trademark; DAW integration permissions; remote privacy; supported SysEx formats. No compatibility is assumed. Begin with a manual/file adapter and one proven read-only MIDI capture path.
