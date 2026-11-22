# Agent Guidelines

Local-first bill manager: Windows WPF desktop app plus a .NET MAUI mobile app, sharing SQLite-backed logic.

## Project layout

- `CrispyBills.csproj` — WPF desktop app, `net8.0-windows`. Root-level `.cs`/`.xaml` files are the app; `MainWindow.xaml.cs` holds most DB and UI logic.
- `CrispyBills.Core` — `net8.0` shared library. It does **not** own its source: it links `Models/*.cs` and `Services/*.cs` from `CrispyBills.Mobile.Android` via `<Compile Include>`. Edit shared models/services in `CrispyBills.Mobile.Android\Models` / `Services`; the MAUI csproj removes those same files from its own compile.
- `CrispyBills.Mobile.Android` — MAUI, `net9.0-android` (adds iOS/Mac Catalyst on macOS, Windows TFM on Windows). **Not in `CrispyBills.sln`** — build it explicitly.
- `CrispyBills.Mobile.ParityTests` — xunit, `net8.0-windows`. References the desktop project with alias `Wpf` (`extern alias Wpf;`) and Core.

## Commands

```powershell
dotnet build CrispyBills.sln                                  # desktop + Core + tests (not MAUI)
Start-Process -FilePath "bin\Debug\net8.0-windows\CrispyBills.exe" -WorkingDirectory "$PWD"
dotnet test CrispyBills.Mobile.ParityTests/CrispyBills.Mobile.ParityTests.csproj
dotnet test CrispyBills.Mobile.ParityTests/CrispyBills.Mobile.ParityTests.csproj --filter "FullyQualifiedName~BillingServiceParityTests"
```

- Mobile build needs JDK + Android SDK paths; `tools/mobile_smoke.ps1` wraps the `-p:JavaSdkDirectory` / `-p:AndroidSdkDirectory` invocation.
- Full regression: `powershell -NoProfile -ExecutionPolicy Bypass -File "tools\test_all_functions.ps1"` (`-SkipBuild`, `-SkipUiPass`, `-UiTimeoutSeconds`). Requires Python 3 on PATH; launches the real desktop exe with `CRISPYBILLS_RUN_AUTOTEST=1` and writes under `%USERPROFILE%\Documents\CrispyBills\db_backups\auto_tests`.
- Release wizard tests: `Invoke-Pester -Path "tools\release\wizard.tests.ps1"` (needs Pester); harness `tools\release\tests\harness.ps1 -StubMode heartbeat -TimeoutSeconds 60`.

## Gotchas

- Kill a running app before rebuilding or the build hits file locks: `Get-Process CrispyBills -ErrorAction SilentlyContinue | Stop-Process -Force`.
- `.vscode/` is gitignored — task definitions exist locally but are not committed; don't rely on them in CI.
- User data lives in `%USERPROFILE%\Documents\CrispyBills` (yearly DBs, notes DB, backups, test artifacts); desktop UI culture in `%LOCALAPPDATA%\Crispy_Bills\settings.json`.
- `VERSION` drives MAUI `ApplicationDisplayVersion`; Android `ApplicationVersion` is derived (`major*1e6 + minor*1e3 + build`). `play-upload.yml` rejects a version code not greater than the last `v*` tag.
- Release publish is local-first: the GitHub release step in `release-build.yml` is disabled; `tools/release/*.ps1` and the wizard are the source of truth. Artifacts go to `artifacts/` (gitignored), not the legacy `publish/` tree.
- Conventional commits drive changelog and versioning (`feat:`, `fix:`, `chore:`, `docs:`, `test:`, `ci:`, `build:`, `release:`).

## 1. Commits and Releases

- Make focused, reviewable commits after appropriate verification; avoid committing unrelated user changes.
- Push verified work directly to the default branch by default. Use a feature branch or pull request when requested or when separate review is warranted.
- Reserve version tags and GitHub releases for major, stable release milestones.

## 2. Standardized Release Assets

Every major stable release must include:

- **Source Zip**: A normalized source archive (`<repo-name>-vX.Y.Z-src.zip`).
- **Terminal Installation Instructions**: Clear instructions in `README.md` for terminal/CLI installation (e.g., `git clone` into plugin directories).
- **Executables (`.exe`)**: If the app compiles or builds an `.exe`, include both:
  1. A portable executable package.
  2. An installation candidate (`.exe` installer / setup executable).
  - *Note*: If a portable version is unfeasible, notify the user and ask for direction before publishing.

## Docs

`docs/TESTING.md`, `docs/RELEASE_AUTOMATION_PLAN.md`, `docs/ANDROID_SIGNING.md`, `docs/PLAY_UPLOAD.md`, `tools/release/README.md`.
