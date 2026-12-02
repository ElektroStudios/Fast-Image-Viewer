---
name: fast-image-viewer
description: Mandatory project skill for Fast Image Viewer (FIV), a VB.NET net48 x64 WinForms viewer focused on instant navigation, asymmetric image caching, bitmap ownership, fullscreen, zoom, safe file operations and xUnit v3 regression tests. Use for any implementation, review, optimization, bug fix, UI change, testing, packaging or documentation in this repository. Usar también para problemas de fluidez, precarga, memoria, hilos, imágenes y navegación.
---

# Fast Image Viewer — project skill

## Non-negotiable priorities

- Preserve the user's central requirement: fast, responsive image navigation, including rapid held keys, direction changes and cache misses. Prefer conservative separation of responsibilities over speculative simplification. No new synchronous decoding on the navigation UI path, arbitrary sleeps, broad locking or unmeasured changes to worker priority or cache order.
- Preserve the current behavior, visual design, keyboard shortcuts, file safety and settings unless explicitly requested otherwise. Never confuse a historical implementation or generated comment with a verified contract. Do not copy rules from unrelated applications.
- The current working tree is authoritative; the recorded baseline and historical notes are context, not a license to revert newer changes. Explicit user instructions, including static-only work, take precedence. Report any conflicts or inaccessible material.

## Required reading

Read [coding-standards.md](references/coding-standards.md) in full before editing code or tests, and [repository-and-standards.md](references/repository-and-standards.md) before working. Read the relevant technical references, and consult the regression history, verification and delivery documents before completing any change.

| Area | Reference |
| --- | --- |
| Cache worker, display requests, concurrency and ownership | [caching-and-concurrency.md](references/caching-and-concurrency.md) |
| Image decoding, metadata, sizing, rendering | [imaging-and-rendering.md](references/imaging-and-rendering.md) |
| Navigation, fullscreen, zoom, rotation and menus | [navigation-and-view-modes.md](references/navigation-and-view-modes.md) |
| Catalog, paths, file commands, settings and wallpaper | [files-and-settings.md](references/files-and-settings.md) |
| Tests, build and performance verification | [testing-and-verification.md](references/testing-and-verification.md) |
| Verified historical lessons and unresolved risks | [lessons-and-regressions.md](references/lessons-and-regressions.md) |
| Versions, changelog, Git and packaging | [delivery-and-release.md](references/delivery-and-release.md) |

## Workflow and definition of done

1. Inspect actual source, project and CI files; identify affected partials, data ownership, thread affinity and test coverage. For performance work establish the baseline first, including warm and cold cache behavior.
2. Identify regression tests and invariants; make the smallest coherent change, including related classic-project Compile entries when needed. Never weaken a test to hide a real failure. Keep the actual source and both test targets compatible.
3. Review all affected state transitions and cleanup paths; ensure stale work cannot publish into a newer folder, selection or closed form. Distinguish expected missing/corrupt files from internal invariant failures.
4. Perform authorized checks following the verification reference. No Windows, native GDI, GUI or performance claim without corresponding actual evidence. Respect static-only requests, and distinguish net10 linked-source checks from net48 integration.
5. Follow the delivery reference, preserve uncommitted changes, give the requested files and English commit text for code changes. Report limitations and any remaining risks in Spanish. Never commit, push or release unless explicitly authorized.
