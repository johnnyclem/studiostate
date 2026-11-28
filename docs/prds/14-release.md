# SS-14 — Implementation roadmap and Definition of Done
Status: proposed | Owner: engineering | supersedes earlier milestone ordering

| Milestone | Deliverable | Dependencies | Gate |
|---|---|---|---|
| M0 | Local repo engine, schema, CLI, fake adapter, IPC | — | deterministic hashes, atomicity, no dangling refs |
| M1 | VST3 pass-through, timeline, capture, project binding | M0 | bit-identical audio, bounded state, service failure safe |
| M2 | Automatic save association and reopen POC | M1 | real save/reopen in two VST3 hosts, evidence classification |
| M3 | Manual/files and validated MIDI/SysEx capture, standalone inventory | M0,M2 | bench proof and unknown/partial semantics |
| M4 | Auto compare on project open, host bridge first spike, AU candidate | M2,M3 | real host matrix, no writes on load |
| M5 | Selective restore and verified readback | M3,M4 | three supported devices, dry run zero writes, partial failure journal |
| M6 | Save As branching, automatic history, retention, export, complete UX | M2,M5 | branch identity, no lost pins, usability |
| M7+ | Rack, audio references, analog vision, NeonLink/mobile/headless, more DAWs, optional remotes/firmware | relevant gates | separate validation per capability |

## Test matrix
G0 REP-01–06: golden encoding, crash/GC/ref conflicts.
G1 PLG-01–06: audio and callback stress, offline bounce, instance dedup.
G2 SAVE-01–07: actual DAW save/reopen/autosave/Save As/duplicate/undo/preset/cached state/failed save; no false confirmation.
G3 CAP-01–07: identity, evidence, malformed input, physical bench.
G4 HIS-01–06 + UX-01–06: diff/branch/pins and five-user workflow.
G5 RES-01–06: no writes in preview/load, stale plan, disconnect, exact verified/partial status.
G6 DAW-01–04: host/OS/format capability matrix.
G7 SEC-01–06: threat review, fuzz, IPC and data consent, realtime safety.
G8 optional RACK/ANA/AUD/INT: capability-specific tests, no claims before passing.

## First sprint
Audit existing repo and license choices; implement canonical manifest and content store + atomic refs; simulated device changes; build local service and minimal VST3 pass-through; embed immutable durable snapshot ref; run two real DAW save/reopen workflows with changed simulated state. Keep hardware writes disabled. Store reproducible evidence (commit, build, host/OS, fixture, actual results). Proposed performance targets not measurements.

## Open decisions
Canonical encoding/implementation language, IPC transport and auth, JUCE/VST3/AU/CLAP licensing, first two host versions, actual three supported bench instruments, exact save semantics per host, retention external refs, plugin path mapping, name/trademark, repository public licensing. No license selected; no compatibility or implementation claims yet.
