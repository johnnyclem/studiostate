# SS-06 — Studio Diff VST3/AU Time Machine
Status: proposed | Owner: plugin | M1

## Product
One instance on master or track after setup; pass-through utility, timeline and studio status. VST3 first; AU for Logic next, CLAP/AAX later after feasibility. JUCE C++ candidate, license review required. macOS local CoreMIDI service first; portable core/service interface.

## Requirements
PLG-01 MUST pass audio unchanged for supported layouts; preserve MIDI where bus/host permits. Zero added reported latency. No blocking I/O, allocations, locks, filesystem, IPC or device calls in audio callback. Bounded observation queue; dropped telemetry reported.
PLG-02 MUST serialize bounded cached reference envelope only; state callback may be on arbitrary host thread. Prebuilt immutable bytes, safe lifetime management, no disk/network/device waits. Copy into host-owned buffer according to API; no promise of host allocation behavior.
PLG-03 MUST bind project/repository UUID and instance ID; one authoritative service owns graph and device I/O. Multiple instances share project, dedup requests, no concurrent hardware writes. Explicit rebinding after duplication when necessary.
PLG-04 MUST degrade to safe pass-through with unavailable service or repository, preserve last known envelope, show stale/missing status. Never silently substitute latest snapshot for pinned one.
PLG-05 MUST offer CAPTURE, DIFF, GEAR, RECALL, EXPERIMENTS; automatic save association per SS-07; optional continuous history per SS-04. No hardware dependency for basic demo.
PLG-06 Standard plugin can see own state and host-provided transport/audio/events, not universally enumerate sibling plugins or private DAW state. Rich access requires bridges or hosted rack. No hardware writes on project loading/instantiation/automation/offline render.
## Acceptance
Bit-identical supported pass-through; zero reported latency; stress callback with stalled service; host save/reopen preserves snapshot ref; multiple instances no duplicate writes; offline bounce no device traffic; missing service/repo handled; at least two real VST3 hosts tested, AU separate gate. See [earlier plugin proposal](../STUDIO_DIFF_VST.md).
