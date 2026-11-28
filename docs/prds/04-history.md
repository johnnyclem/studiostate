# SS-04 — Studio Diff, Time Machine and branching
Status: proposed | Owner: core/UX | M1–M6

## Requirements
HIS-01 MUST compare two snapshots or snapshot vs current observed state. Semantic diff for known decoded fields, hash-level binary diff otherwise. Classify added/removed/changed/matched/unknown/missing/stale; do not equate unknown with matched.
HIS-02 MUST render history by wall-clock time, optional song position, branch, capture trigger, named checkpoint and save evidence. Same state may have many save associations; don't create duplicate content objects.
HIS-03 MUST support named/pinned checkpoints, tags (album/live set), manual notes and sound bookmarks. Automatic checkpoints coalesce bursts under configurable policy; never silently discard pinned snapshots.
HIS-04 SHOULD allow creative branches, selective adoption of patch/kit/routing from another branch, explicit conflict preview and provenance. Branch selection changes desired state only.
HIS-05 Session archaeology: correlate recorded project/save identity with available snapshots; show uncertainty if timestamp/identity mismatch. No inference that the last observed state was present at recording time unless evidence supports it.
HIS-06 Dependency Doctor: compare required plugins, versions, files, instruments and permitted firmware identities; missing assets actionable. No automatic install.
## Acceptance
Golden diffs include opaque binary, unknown, stale, absent, changed and moved routes. Timeline selects correct checkpoint; branch isolation and selective merge; retention protects named and embedded refs; repeated save does not duplicate state; no hardware writes while browsing. Example charts: [branches](../diagrams/branches.svg), [diff](../diagrams/diff.svg).
