# SS-03 — Studio capture and device adapter SDK
Status: proposed | Owner: integrations | M0/M3

## Scope
Capture supported digital hardware, software files, DAW metadata and manually supplied state. Inventory supports manual entry and non-destructive discovery via CoreMIDI and later other transports. FM-1, MPC Sample, Elektron, Korg and other devices are candidates, not certified.

## Requirements
CAP-01 MUST bind stable local device UUID to confirmed physical endpoint; serial/revision when available; ambiguous same-model devices require explicit mapping. Never infer exact hardware revision from VID/PID alone.
CAP-02 Adapter contract: discover, identify, capabilities, capture, normalize, diff, plan, apply, verify, recover. Versioned typed results with scope, evidence, unsupported and failure. Read-only adapter audit; even inquiry messages may have side effects.
CAP-03 MUST record evidence per field: observed/readback, command-observed, inferred, user-supplied, unavailable; source, capture time, confidence and freshness. MIDI CC observed outbound is not proof of actual state.
CAP-04 MUST support manual/file adapter, bounded SysEx capture of known supported dumps, raw artifacts with hashes, semantic decode only for known schema. Validate lengths/checksums/manufacturer/model, rate limits, timeouts. No arbitrary imported SysEx execution.
CAP-05 SHOULD capture patch names, bank/program, CC maps, tuning, firmware identity, kit/project/sample refs, routing/tempo and device settings where supported. File capture uses authorized folders and stable reads; incomplete writes flagged.
CAP-06 Automatic capture: opt-in scope, coalesce automation, periodic bounded readback only if safe; no polling during performance lock. Track last observed vs last verified; no hidden monitoring. Offline service/device reports partial or stale state.
CAP-07 MUST single writer per endpoint; device disconnect/hotplug changes identity generation, cancels stale plans. Capture never triggers update/restore.
## Acceptance
Fake and real adapters: duplicate endpoints, partial dump, corrupt SysEx, timeout, hotplug, unsupported parameter, missing files, unobserved knob change, MIDI echo and bounded capture. Bench logs include target revision, adapter version, raw hash and readback. No claims beyond observed fields.
