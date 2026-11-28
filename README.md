# StudioState

**Version control for your studio.**

Never lose a sound again. StudioState preserves the creative environment that produced a piece of music: instruments, firmware, patches, projects, samples, routing and physical settings. Recall is a proposed application name; NeonLink is an optional hardware integration.

![StudioState architecture](docs/diagrams/architecture.svg)

## The idea

| Git | StudioState |
|---|---|
| Repository | Studio or musical project |
| Commit | Studio snapshot |
| Branch | Creative experiment |
| Diff | Changes to instruments and settings |
| Checkout | Select a desired studio configuration |
| Tag | Album or performance milestone |
| Dependency | Instrument, firmware, plugin, sample |
| Lockfile | Pinned environment |
| Remote | Shared or backed-up studio |
| Build | Reconstruct supported musical state |

Git records changes; Terraform plans reconciliation. StudioState combines both concepts without assuming that every instrument can be read or restored automatically.

![Creative branches](docs/diagrams/branches.svg)

## Documentation

**[Current PRD suite (v0.2)](docs/prds/README.md)** — 14 requirements documents, including the flagship Studio Diff plugin and automatic DAW-save checkpoints. This suite supersedes earlier milestone ordering; existing documents below remain background references.

- [Studio Diff / Time Machine](docs/STUDIO_DIFF_VST.md)
- [Automatic DAW project-save association](docs/prds/07-save-lifecycle.md)
- [Current implementation roadmap](docs/prds/14-release.md)
- [Product requirements](docs/PRODUCT.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Capture and restore](docs/RESTORE.md)
- [Roadmap and validation](docs/ROADMAP.md)
- [Competitive landscape](docs/LANDSCAPE.md)
- [Lockfile specification](spec/LOCKFILE.md) and [example](examples/studio.lock.yaml)
- [Interactive concept](design/index.html) (open locally in a browser)
- [Semantic diff](docs/diagrams/diff.svg) and [restore plan](docs/diagrams/restore.svg)

## Status
Design-stage project, not working device management software. All UI data is illustrative. No hardware support, restoration, trademark clearance or license choice has been verified. No proprietary firmware is distributed.
