# Historical lessons and open risks

Source basis: the initial viewer conversation (including several rejected prototypes), the refactoring/tests and renderer conversation, README, Docs/CHANGELOG.md and the inspected Git history. Historical assistant assertions are not verified facts. Only project-relevant requirements are retained; initial comparisons with unrelated image viewers, private paths, conversational filler, obsolete code and invented explanations are excluded.

## Regression history to preserve

| History | Permanent lesson |
| --- | --- |
| Full directory of decoded bitmaps used >6 GB for ~500 MB of files | Bounded asymmetric decoded cache; estimate actual memory instead of compressed sizes. No preload-all regression. |
| Holding PageUp/PageDown or arrows stalled UI and left the wrong bitmap | No synchronous fallback decode on navigation miss; coalesce input, preserve current generation, ensure title/metadata/bitmap agree. |
| `Object is currently in use elsewhere` during rapid navigation | Don't dispose displayed/cache-published GDI objects from worker; enforce ownership and retirement. |
| Early desired-index/16ms animation and disposal attempts rejected | Don't revive discarded prototypes merely because they appear in the transcript. The current accepted navigation gating and 50ms timer are the baseline. |
| Horizontal scrollbar covered by bottom controls | TableLayoutPanel separation; don't use z-order/Anchor/bounds guesses or regress centered 1:1. |
| Left/right gave focus to Prev/Next instead of navigating/panning | Consume relevant command keys correctly regardless of focused control. |
| Fullscreen left taskbar visible or flickered with FormBorderStyle changes | Native style/bounds transition; use Screen.Bounds, preserve restore state. No arbitrary redraw hacks. |
| Busy cursor didn't appear on slow original decode | Existing Cursor.Current wait feedback; restore on error; long-term async work must be coherent. |
| Middle/right double-click activated 1:1 | MouseDoubleClick with left-button check. |
| Fullscreen ended on navigation | Sticky fullscreen; exit only explicit mode transition, not ordinary image change. |
| v1.0.1 zoom/rotation fixes | Preserve center, orientation and dimension caps, including actual-size resize and file removal. |
| b8ec6e9 v1.0.2 | Clamp resize to >=1, clean bitmaps on failure, handle metadata failure, reuse worker on refresh, invalidate pending display on clear. |
| FormRegressionTests failed in reflection cleanup | WithEvents members are properties; handle both, don't weaken tests or change app unnecessarily. |
| Sonar null conditional then direct dereference in fullscreen | Check layout invariant once, fail explicitly, resume layout in Finally; safe title on empty list. |
| 9abb955 v1.0.3 | Reset throttle on key release; accepted requests alone update timestamp. |
| e426a07 | Native shortcuts, unique mnemonics, menu dismissal recovery and validation, without touching processing pipeline. |
| ca8e58b / 9cc3000 v1.0.4 | Actual version in Source/My Project and installer, dark renderer documented; don't create stray source tree. |
| 4c94d67 | Preserve existing scoped NOSONAR in renderer declarations, not blanket suppressions. |

## Current static audit candidates (not reproduced, not pre-authorized fixes)

1. `StopWorkerAndClearCache`: Join(1000) result ignored, `_cancelWorker` reset False even if worker is still decoding. It may resume or publish after clearing. `OnFormClosing` similarly disposes after bounded join and does not invalidate `_displayGeneration` before all demand loads. Review session identity, cancellation, timer and wait-handle lifetimes. Avoid blocking UI indefinitely.
2. `WorkerLoop`: pass invalidation checked before decode, not consistently after decode and before TryAdd. Old work can publish into a refreshed cache. Catalog/map/version reads span multiple locks; a consistent snapshot is needed. A callback may run after a handle is destroyed; IsHandleCreated alone is not an atomic dispatch guarantee. Review stale progress and completion (center alone is not a session ID).
3. `DisplayCurrentImage`: stale check and TryAdd are separate, cache entries captured by posted callbacks may retire before delivery; DrainPendingDisposal retains current image only, not future references. `ScheduleDisplay` updates metadata via unversioned BeginInvoke. Navigation may remain gated if decode returns Nothing/throws and no callback sets a recoverable state. Investigate with deterministic tests; do not simply remove `iscurrentimagedisplayed` or swallow exceptions.
4. `RefreshAfterSourceFileRemoval` directly disposes removed cached Bitmap before detaching PicBox.Image, then calls LoadDirectory and DisplayCurrentImage again. Validate ownership, repeated dispatch, empty folder state, and generation timing. `DeleteFile` cancellation configured DoNothing; verify whether refresh happens after cancellation and avoid falsely reporting deletion.
5. Actual-size original load, some zoom/rotation operations and folder enumeration remain synchronous. They are distinct from navigation cache-miss behavior; inspect responsiveness with large images before claiming the whole UI never blocks. Preserve visual fidelity and ownership. Verify bounds/restore on non-primary monitors and DPI. Check native return values and proper resource ownership in local interop declarations.
6. Existing cache dictionary comparer differs from catalog index's explicit OrdinalIgnoreCase; review normalization and identity across case aliases. Long path helper checks IsPathRooted, which alone is not a fully qualified path guarantee. Codec/shell support is operation-dependent. Extension admission is not proof of decoding support.
7. Some user actions are destructive (permanent delete, bulk recycle, wallpaper). Ensure current file identity and explicit intent, cancellation and safe cleanup; never exercise on real user data. Check renderer visual behavior and menu keyboard accessibility on Windows, not by inspecting colors alone.

Document concrete findings with method, condition, evidence and risk. Only address within the user's authorized scope; an unrelated risk is not permission to redesign the project. Correct a hypothesis if actual runtime evidence disagrees.
