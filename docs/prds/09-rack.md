# SS-09 — Studio Diff Rack
Status: proposed | Owner: plugin hosting | M7+

## Goal
Optional host-within-host instrument/effect chain with deeper access to child plugin exposed parameters and serialized state than generic sibling inspection. Independent from standard Studio Diff utility.

RACK-01 MUST capture chain order, stable child instance ID, plugin format/vendor/identifier/version, parameter metadata and opaque serialized state hash. Never claim private state semantic decode when unavailable.
RACK-02 MUST plan selective recall of child state and chain topology, validate installed compatible versions and layouts, report missing plugins; no automatic downloads or arbitrary executable loads from imported manifests.
RACK-03 MUST perform scanning and state handling outside realtime callback with bounded work; isolate scanner where practical; protect host stability, handle crashes and plugin incompatibility. Report actual latency/tail and compensate according to host API; no zero-latency promise for hosted chain.
RACK-04 MUST avoid audio discontinuity or unsafe hot replacement; changes requiring interruption ask for confirmation and stop transport when necessary. Version history independent of DAW undo.
RACK-05 SHOULD support A/B patch auditions, chain presets, selective merge, dependency doctor and portable references. No redistribution of third-party plugin binaries.
## Acceptance
Two known child plugins, state capture/change/restore, chain reorder, missing version, scanner crash, state blob corruption, sample-rate/layout change, offline bounce, latency reporting, no callback blocking. JUCE hosting example candidate; licensing and nested plugin compatibility unverified.
