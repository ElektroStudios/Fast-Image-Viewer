# Testing and verification

## Test architecture

- Use the existing xUnit v3 project; do not switch to MSTest or add an unnecessary second test suite. `CacheWindowTests`, `CatalogTests`, `DeferredDisposalTests`, `FileSizeFormatterTests`, `ImageSizingTests`, `PathTests` cover pure logic. `Windows/BitmapLoaderTests`, `Windows/FormRegressionTests`, `Windows/WindowsPathTests` cover Windows-specific behavior. `TestAssembly.vb` controls assembly test execution. Inspect actual test attributes and helpers before editing.
- net48 references the built net48 application with InternalsVisibleTo("FastImageViewer.Tests"). net10.0 links Core/*.vb, AppGlobals.vb and Helpers/PathHelper.vb directly, excludes Windows/**/*.vb. A net10 pass only establishes linked-source behavior under that runtime. It cannot verify WinForms, GDI+, Shell, native paths or the built app. Do not insert stubs in delivered code or remove Windows tests to get a green result. Historical report: 139 portable cases passed; 29 Windows cases compiled, not executed there. Those numbers are NOT current execution results.
- Forms run on STA, with controlled timers and isolated files/settings. `FormRegressionTests.ReadField` must handle fields AND readable non-indexed properties (VB WithEvents is compiled as a property with a backing field). Fail with MissingMemberException rather than NullReferenceException. Do not allow cleanup exceptions to obscure assertion failures; don't dispose synchronization handles until workers have actually stopped. Preserve the existing checks for worker reuse, deferred disposal and generation invalidation. Do not run against live folder, recycle bin, registry, wallpaper or personal settings; use unique temp fixtures or injected boundaries.
- New coverage: clamped/asymmetric cache ordering, count/radius extremes, zero dimensions, duplicate publish/dispose, missing/corrupt/removed image, stale generation between queue and publish, old worker after cancellation timeout, close with decode pending, old metadata/progress callbacks, changing folder while index unchanged, one/many/zero items, delete/move cancellation, next/previous throttle release, keyboard focus, 1:1 scroll and fullscreen persistence. Use barriers/events and explicit timeouts for concurrency; avoid arbitrary sleeps. Never treat a helper-only test as a UI test.

## Authorized Windows verification

Read current solution/project/CI first. Use actual installed .NET 10 SDK and Visual Studio MSBuild with .NET Framework 4.8 targeting pack and Windows desktop. Do not install tools, change NuGet configuration or run builds if the user requests static-only. Use native x64. AppVeyor at inspected revision restores, MSBuilds Release, then `dotnet exec .../net10.0/FastImageViewer.Tests.dll` (portable only). Sonar uses MSBuild Release and `GenerateResourceUsePreserializedResources=false`. Neither pipeline alone establishes Windows UI or net48 test success. If CI changes, follow actual configuration, not stale transcript claims of a separate Windows test workflow.

Example Windows PowerShell from repo root (detect tool availability, no automatic installs; invoke the discovered MSBuild path):

```powershell
$solution = 'Source\Fast Image Viewer.slnx'
$tests = 'Source\Fast Image Viewer.Tests\Fast Image Viewer.Tests.vbproj'
$msbuild = Get-Command MSBuild.exe -ErrorAction SilentlyContinue
if (-not $msbuild) { throw 'MSBuild not found. Use a Visual Studio Developer PowerShell or locate it with vswhere.' }
dotnet restore $solution
if ($LASTEXITCODE -ne 0) { throw 'Restore failed.' }
& $msbuild.Source $solution /p:Configuration=Release /p:Platform=x64 /p:GenerateResourceUsePreserializedResources=false /m
if ($LASTEXITCODE -ne 0) { throw 'Build failed.' }
$results = Join-Path ([System.IO.Path]::GetTempPath()) ('FIV-tests-' + [Guid]::NewGuid().ToString('N'))
[void][System.IO.Directory]::CreateDirectory($results)
foreach ($target in @('net10.0', 'net48')) {
    dotnet test $tests -c Release -p:Platform=x64 -f $target --no-build --logger "trx;LogFileName=$target.trx" --results-directory $results
    if ($LASTEXITCODE -ne 0) { throw "Tests failed: $target" }
    $trxPath = Join-Path $results "$target.trx"
    if (-not (Test-Path -LiteralPath $trxPath -PathType Leaf)) { throw "Missing TRX: $target" }
    [xml]$trx = Get-Content -LiteralPath $trxPath -Raw
    $counts = $trx.TestRun.ResultSummary.Counters
    if (-not $counts -or [int]$counts.executed -le 0 -or [int]$counts.failed -gt 0) { throw "Invalid or failing test run: $target" }
    $counts | Select-Object total, executed, passed, failed, notExecuted, inconclusive, error, timeout, aborted
    if ([int]$counts.passed -ne [int]$counts.total) { Write-Warning "Not all cases passed: $target. Inspect TRX outcomes." }
}
```

The command example assumes the VSTest adapter/SDK path in the inspected test project. If the current project uses Microsoft.Testing.Platform or the SDK selects a different runner, inspect its actual CLI help and use its supported reporting arguments; do not guess flags or treat missing TRX as a pass. Inspect actual per-case outcomes, including error/aborted/timeout/inconclusive/skipped. Only report an all-passing run if all intended cases ran and passed. Never use stale --no-build output; first build the same configuration, target and architecture.

## Performance/visual acceptance

Compare before/after on the same Windows x64 machine, display resolution/DPI and dataset of large images (including 4K/8K, mixed formats, invalid files), with identical cache settings and resize policy. Measure cold miss versus warm hit separately; capture key-to-correct-image latency (median/tail), sustained navigation/key-repeat and direction changes, UI heartbeat/stalls, cache fill time, CPU, peak private bytes/working set, GDI handles, queue/worker counts and recovery after repeated folder changes. Log out of the hot path or sample measurements to avoid observer effects. No invented performance threshold or benchmark claim. Test normal maximized, fullscreen including taskbar, 1:1 both scrollbars/center/pan, zoom/rotation and monitor resize, menu keyboard/disabled appearance, cancel and close during load. A static review or compilation cannot establish the visual result. If no Windows test environment, state which checks remain for the user.
