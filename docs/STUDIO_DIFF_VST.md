# PRD-005 — Studio Diff / Time Machine
Status: proposed | Version 0.1 | 2026-11-27

## Vision
StudioState inside the musician's existing DAW. A timeline of meaningful creative checkpoints, semantic diffs, branches, and verified recall. VST3 audio-pass-through utility on master or track, optional AU/CLAP later; no hardware dependency. Recall is explicit, not destructive audio undo.

## Capability boundaries
A normal VST3 instance owns its own serialized state and receives host-provided transport/audio/parameters/events; it cannot universally enumerate sibling plugins, read their private state, or inspect a complete DAW session. Use optional host-specific bridges (Ableton Max for Live Live Object Model, others after research), explicit project-file snapshots, or an optional hosted-plugin rack which owns its children. Host-specific APIs expose only supported fields. External hardware capture via StudioState daemon adapters and CoreMIDI, not assumed through plugin MIDI buses. References: https://docs.juce.com/develop/classjuce_1_1AudioProcessor.html ; https://help.ableton.com/hc/en-us/articles/5402681764242-Controlling-Live-using-Max-for-Live

## UX
Timeline by wall clock and optional song position; select checkpoint to compare with current state or another checkpoint. CAPTURE, DIFF, GEAR, RECALL, BRANCH. Auto-capture opt-in, debounced meaningful changes with bounded retention. Manual checkpoint notes and tags. Optional audio reference audition later, explicitly enabled and bounded, not an audio rewind guarantee. Display capture scope, unknown fields and missing artifacts. Branch navigation changes desired state only; restore preview required. No flashing from plugin recall.

## Architecture
Plugin (JUCE C++ candidate, license review required) communicates through authenticated local IPC with a single StudioState service. Service owns object storage, version graph, MIDI ports, adapters, plan/apply and concurrency. Plugin state stores schema, repository/project UUID, pinned snapshot ID, UI prefs; no large sample blobs or credentials. Missing service/repo -> pass-through and clear offline state; no auto restore on session load, plugin instantiation, automation or offline bounce. Multiple instances use explicit project binding and idempotent command IDs; single writer per hardware endpoint.
Audio callback: untouched audio/MIDI for enabled pass-through, no allocations, locks, disk, IPC, or device I/O. Transport observations copied via bounded lock-free queue; all capture and UI work outside callback. Never use host save callback as trigger for hardware writes; serialized state is bounded cached reference. Host project reopening resolves snapshot read-only. Offline rendering never sends external device commands.

## Requirements
SD-01 manual checkpoint with message and observable scope.
SD-02 timeline compare and semantic diff; opaque blobs show hash change, unknown never treated unchanged.
SD-03 branch/tag and selective restore plan; separate explicit apply, recheck identity and stale state, journal and verify each operation.
SD-04 optional continuous capture of permitted observable changes, coalesce automation bursts, no full studio dump on every CC, configurable retention and pinned snapshots.
SD-05 track or master instance links to a shared project; no duplicate capture or conflicting device writes.
SD-06 host bridge for Ableton Live initially: enumerate supported tracks/devices/parameters; document unsupported state, use stable mapping and explicit rebinding when IDs change.
SD-07 self-contained export/import of permitted artifacts, or explicit missing dependency report.
SD-08 local plugin audio pass-through and reliable host state recall, including unavailable daemon and offline bounce.

## Delivery
M0 service and fake adapter; M1 VST3 pass-through + capture/history/diff + project binding; M2 real hardware capture and verified recall; M3 Ableton bridge and optional automatic capture; M4 hosted rack, AU/CLAP, audio references, additional DAWs.
## Acceptance
Bit-identical pass-through for supported layouts; zero added reported latency; no blocking callback under service loss; no hardware writes during save/load/automation/bounce; two plugin instances do not duplicate writes; stale plan and disconnected device rejected; missing repository safe; snapshot reopen preserves ID; host validation in at least two VST3 DAWs; bridge capability and bench evidence separately recorded. Plugin and service remain local-first; no trademark or licensing clearance yet.
