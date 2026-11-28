# SS-01 — Product vision and family
Status: proposed | Owner: product | M0–M6

## Thesis
The creative environment is an artifact worth preserving. Git records changes; Terraform reconciles actual state to desired configuration; Time Machine makes history accessible without version-control expertise. Studio Diff brings that combination into a musician's existing DAW.

## Jobs
Musician: press Save as usual and later recover a sound without replacing today's arrangement. Live performer: compare gear to a known set before playing. Firmware enthusiast: record version identity and branch experiments. Producer: share permitted assets and explain dependencies. Analog musician: restore using photographs and instructions.

## Family
Studio Diff (VST3 initially; AU next): timeline, save association, compare and recall. StudioState: local core/service, CLI and standalone macOS application. Studio Diff Rack: host child plugins for deeper state capture. NeonLink: optional hardware node, not a dependency. Mobile and Linux appliance later. No mandatory cloud/account/subscription; optional remote later.

## Requirements
PROD-01 MUST make ordinary project save association automatic after initial consent and setup, with truthful freshness/coverage. No additional interaction on ordinary saves.
PROD-02 MUST enable history and comparison with fake adapters before real hardware.
PROD-03 MUST preserve unsupported/unavailable/manual state as such; never claim universal recall or perfect sound reproduction.
PROD-04 MUST allow local offline operation and portable export of permitted assets.
PROD-05 MUST keep capture, preview and apply separate. Firmware never changes merely by opening a song.
PROD-06 SHOULD make branching understandable as Experiments, snapshots as Checkpoints, and apply as Recall.
PROD-07 SHOULD support sound bookmarks, dependency doctor, session archaeology, performance lock and recovery.
## Success
First demo: save/reopen real DAW projects with two distinct simulated states; then capture/change/restore supported settings on three bench instruments with readback. Five-user usability study: ordinary saves need zero extra actions after setup; users can find and preview an older patch without assistance. Proposed product names StudioState and Studio Diff; Recall alternative; no clearance. Competitive landscape is preliminary.
