# StudioState / Studio Diff — requirements suite
Version 0.2 | 2026-11-27 | Proposed, not implemented

StudioState is the local-first repository and reconciliation engine; Studio Diff is the flagship DAW Time Machine. Studio Diff Rack, standalone desktop, mobile, NeonLink and headless clients share the engine. Recall remains a possible name, not a separate mandatory product.

This suite is the current product direction and supersedes earlier milestone ordering in [ROADMAP](../ROADMAP.md) and [STUDIO_DIFF_VST](../STUDIO_DIFF_VST.md). Existing design material remains useful background. Automatic save association defaults on **after explicit initial setup and consent**; continuous observation and audio recording have separate controls. No automatic hardware writes. All compatibility, timing and UX targets below are proposed, not measured.

| ID | PRD | Dependency |
|---|---|---|
| SS-01 | [Product family](01-product.md) | — |
| SS-02 | [Repository and lockfile](02-repository.md) | 01 |
| SS-03 | [Capture and device adapters](03-capture.md) | 02 |
| SS-04 | [Diff and creative history](04-history.md) | 02,03 |
| SS-05 | [Restore and reconciliation](05-restore.md) | 03,04 |
| SS-06 | [Studio Diff plugin](06-plugin.md) | 02,04 |
| SS-07 | [Automatic project-save association](07-save-lifecycle.md) | 02,06 |
| SS-08 | [DAW bridges](08-daw-bridges.md) | 06,07 |
| SS-09 | [Studio Diff Rack](09-rack.md) | 06 |
| SS-10 | [Analog recall and audio references](10-analog-audio.md) | 03,04 |
| SS-11 | [Clients, portability and NeonLink](11-integrations.md) | 02,03,05 |
| SS-12 | [UX and interaction](12-ux.md) | 04–08 |
| SS-13 | [Security, privacy and reliability](13-security.md) | all |
| SS-14 | [Roadmap and acceptance gates](14-release.md) | all |

Background: [original product](../PRODUCT.md), [architecture](../ARCHITECTURE.md), [restore](../RESTORE.md), [competitive landscape](../LANDSCAPE.md), [lockfile draft](../../spec/LOCKFILE.md), [example](../../examples/studio.lock.yaml), [interactive concept](../../design/index.html), [VST proposal](../STUDIO_DIFF_VST.md).

MUST = release gate for assigned milestone; SHOULD = planned enhancement; MAY = optional. Each numbered requirement is traceable to acceptance tests. No source licenses, trademarks or DAW compatibility have been certified.
