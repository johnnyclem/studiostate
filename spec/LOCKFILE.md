# Studio lockfile — v0.1 draft
`studio.lock.yaml` is a human-readable manifest of desired or captured state. YAML is an interchange proposal, not a finalized canonical hash encoding. See [example](../examples/studio.lock.yaml).

Required: schema, studio, snapshot identifier, devices, routing, transport. Each device has stable local ID, model and optional hardware revision, firmware identity, state artifacts, MIDI channel and evidence status. Artifacts reference full SHA-256 digest; optional media type, byte length, origin and license. Never embed secret tokens. Relative manual references must resolve inside the archive. Unknown values explicit; missing values are not defaults. IDs are unique; route references resolve to known endpoints; channels 1–16. Firmware/package identities are descriptive, never executable instructions.

A commit envelope separately stores parent IDs, canonical manifest hash, timestamp and message. Lockfile exports may omit restricted assets while retaining hashes and acquisition instructions. Import validates version, bounded sizes and digests before staging; never applies state automatically. Future schema migration preserves unknown fields or rejects unsupported versions explicitly.

Example digests and snapshot IDs are placeholders, not actual verified content. A production validator must reject them.
