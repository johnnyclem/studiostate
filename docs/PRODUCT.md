# PRD-001 — Product vision
Status: proposed | Version 0.1

## Problem and audience
Electronic musicians lose creative state across DAWs, synths, samplers, effects and analog equipment. Files alone do not capture the environment. Target DAWless musicians, producers, live performers, sound designers and firmware experimenters.

## Requirements
- P01 Local-first inventory: discover MIDI endpoints; manually register physical devices; distinguish identical units and unknown identities.
- P02 Capture: collect supported SysEx dumps, patch files, DAW projects, sample references, MIDI routing, tempo, firmware identity and manual records. Every field records provenance and completeness.
- P03 Version: immutable snapshots, messages, timestamps, branches and tags; content-addressed deduplication. Dirty state and selective commit.
- P04 Diff: semantic parameter changes where decoded; binary artifact change otherwise; unknown is not unchanged.
- P05 Branch: create experiments without touching hardware. Selectively adopt patches or kits from another branch, with conflict preview. No automatic merge of opaque binaries.
- P06 Recall: inspect current state, plan desired state, approve and apply supported operations, verify results. Never implicitly flash firmware.
- P07 Time Machine: optional bounded background capture of observable changes; distinguish outgoing MIDI commands from confirmed device state. No hidden monitoring.
- P08 Analog: photos, knob annotations, patch cable diagrams, manual checklist. Future vision estimates require user confirmation.
- P09 Reproducibility: export a lockfile and permitted assets; distinguish exact restoration from approximation, missing hardware and unavailable proprietary assets.

## MVP
Native macOS app with CoreMIDI, CLI, local repository, generic manual profiles, supported SysEx capture/restore, file imports, snapshot history, diff, branches/tags and dry-run planner. No mandatory cloud, firmware flashing, AI or automatic DAW integration.

## Success
Demonstrate three supported instruments captured, changed and restored with independently verified supported settings. User can create and compare branches offline. Missing/unsupported fields remain explicit. No writes on dry run.

## Future
Mobile capture, headless service, NeonLink nodes, DAW adapters, optional remotes, collaborative environments, publishable lockfiles and firmware management with separate safety gates.
