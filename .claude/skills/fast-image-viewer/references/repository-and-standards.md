# Repository and engineering standards

## Inspected baseline

- Repository: `ElektroStudios/Fast-Image-Viewer`; main revision `4c94d671b2848089270c7b61a5def1590696f023` (88 commits inspected through GitHub). The supplied archive was used for local source inspection because git clone could not resolve github.com. The remote version correction `9cc3000` puts AssemblyVersion/FileVersion at 1.0.4.0 in the real `Source/` project; the local archive may still say 1.0.3.0. The final `4c94d67` changes renderer class declarations with scoped NOSONAR comments. Re-read the current checkout rather than overwriting either difference.
- Solution `Source/Fast Image Viewer.slnx`, x64 only. Application `Source/Fast Image Viewer/Fast Image Viewer.vbproj`: classic .NET Framework 4.8 WinExe, VB application framework `My.MyApplication`, empty root namespace. Explicit Compile includes. Test project `Source/Fast Image Viewer.Tests/Fast Image Viewer.Tests.vbproj`: SDK-style x64, net48 and net10.0, assembly/root namespace `FastImageViewer.Tests`, xUnit v3 4.0.3, runner 4.0.1, Microsoft.NET.Test.Sdk 18.12.0. net48 references the app; net10 links selected source, not a port of the viewer.
- Main dependency Ookii.Dialogs.WinForms 4.0.0 (PackageReference); System.Drawing, Windows.Forms, Configuration, Numerics and other framework references. No packages.config or System.Resources.Extensions in the inspected project. Resource serialization false in app and Sonar. Do not resurrect removed packages or migrate the project for sandbox convenience. The actual checkout wins.
- Main project global Option Strict On, Explicit On, Infer On; handwritten new code must use explicit Option Infer Off per coding standards. Existing mixed formatting and generated files remain untouched outside scope. Do not perform blanket project-option changes. The test project uses Strict On/Explicit On/Infer Off.

## Source map (paths below relative to `Source/Fast Image Viewer/`)

| Location | Responsibility |
| --- | --- |
| `AppGlobals.vb`, `CachedImage.vb`, `DesktopWallpaperStyle.vb` | Supported extensions, navigation constants, cached pixels/metadata, wallpaper choices |
| `Core/CacheWindow.vb`, `Core/ImageFileCatalog.vb` | Cache range/order and file catalog/index/anchor |
| `Core/ImageSizing.vb`, `Core/FileSizeFormatter.vb`, `Core/DeferredDisposalQueue.vb` | Allocation-free sizing, formatted sizes, deferred resource retirement |
| `Imaging/BitmapLoader.vb`, `Imaging/CachedImageLoader.vb` | Detached PArgb bitmaps, metadata transaction |
| `Forms/Form1.vb` | State, startup, shutdown, event routing, WinForms lifecycle |
| `Forms/Form1.Caching.vb`, `.Display.vb`, `.Navigation.vb` | Cache worker, demand load, display and keyboard throttling |
| `Forms/Form1.Files.vb`, `.FileCommands.vb`, `.Wallpaper.vb` | Catalog operations, shell commands, wallpaper |
| `Forms/Form1.Layout.vb`, `.ViewModes.vb`, `.Painting.vb`, `.Settings.vb` | Runtime controls/menu, fullscreen/1:1/zoom/rotation, paint and panning, preferences |
| `Forms/Form1.Designer.vb`, `Forms/AboutBox1.*`, resources | Designer-owned artifacts; retain designer usability |
| `Rendering/DarkModeColorTable.vb`, `Rendering/DarkModeToolStripRenderer.vb` | Shared flat dark menu renderer |
| `User Controls/SafePictureBox.vb`, `Win32/NativeMethods.vb`, `Win32/` | PictureBox painting and Windows interop; inspect declarations locally |
| `Helpers/PathHelper.vb`, `DevCase/`, `MySettings_Flexible.vb`, `My Project/Settings.settings` | Paths and flexible settings provider |
| `Hotkeys.txt` | Distributed shortcut reference (copied to output) |

Keep the seven extracted logic responsibilities and focused partials. Do not split further just to reduce line count; preserve coordination semantics and avoid virtual/interface dispatch or allocations in hot paths without justification. A comment written by a previous AI is not evidence; trace the actual call path and validate the claimed behavior.

## Project-specific exceptions

- The existing application is a dark image-focused viewer, not a generic light/dark switch suite. Do not impose another application's theme architecture, pause behavior, or UI controls. Use the actual design and palette. Native-only Windows behavior requires Windows verification.
- The net10 target is for portable tests and does not authorize net10-only APIs in shared app code. `ConcurrentDictionary.TryAdd` exists on net48; do not confuse it with `Dictionary.TryAdd`.
- Retain existing documented narrow NOSONAR declarations; do not spread them to avoid real findings. Respect the user's strict static-only task boundaries.
