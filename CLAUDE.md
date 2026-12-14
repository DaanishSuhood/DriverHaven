# DriverHaven

Windows 10/11 app that lists the driver updates Windows Update offers and installs the ones the user picks, after a
restore point and a backup of the drivers being replaced. C#, .NET 10 (`net10.0-windows`), WPF with
CommunityToolkit.Mvvm, Microsoft DI and Serilog. `DriverUpdater.sln`: `src/DriverUpdater.Core` (services, no UI),
`src/DriverUpdater.App` (WPF, builds `DriverHaven.exe`), `tests/DriverUpdater.Core.Tests` (xUnit).

## Build

- `dotnet build DriverUpdater.sln` (no warnings); `dotnet test tests\DriverUpdater.Core.Tests`.
- `.\publish.ps1` runs the tests and won't publish if they fail. It writes `artifacts\publish\DriverHaven.exe`
  (self-contained single file), `artifacts\installer\DriverHaven-Setup-<version>.exe` (Inno Setup 6) and
  `artifacts\SHA256SUMS.txt`; `-SkipInstaller` skips the setup. Version: `<Version>` in `DriverUpdater.App.csproj`.
  Releases aren't code-signed, so the checksums are what users check.
- Keep trimming off: Windows Update is reached through COM via `dynamic` (`dotnet build` can't resolve a
  COMReference), and trimming breaks that.
- Never change the installer's `AppId`: upgrades find the old install through it.
- Debug builds take `--sample` (`--sample-no-restore-point`, `--sample-restart-pending`) to walk the flow with
  simulated services; nothing on the PC changes. Release builds drop `Sample/`; keep it that way.
- Tests cover Core with fakes. They can't cover a real search, install, restore point or forced restore: check those
  by hand on a real PC.

## Safety

`InstallOrchestrator` runs: pending-restart check → restore point → backup → download all → install one at a time.
`InstallOrchestratorTests` pins this order and each stop below.

- **Windows Update only**, through the WUA API with `ServerSelection = ssWindowsUpdate` (Microsoft directly, even on
  WSUS PCs). The opt-in GPU check only asks NVIDIA's lookup and links to vendor pages; it must never download or
  install from them. Links open through `explorer.exe`, https only, so the browser doesn't run as administrator.
- **Restore point first.** If none is usable the user is asked, default No, and No stops with nothing changed.
  `CreateRestorePoint` returns 0 even when Windows skips creation (one per 24 h by default), so
  `RestorePointInterpreter` compares sequence numbers. Restoring a backed-up driver also makes a restore point first.
- **Backup before install:** `pnputil /export-driver` for third-party (`oem*.inf`) packages, each once, into
  `%ProgramData%\DriverHaven\Backups\<timestamp>\` with `manifest.json`. Inbox drivers are skipped: Windows keeps them.
  One failed export is recorded and the install goes on; if the backup can't be written at all, nothing is installed.
- **Pending restart:** asked, default No. A failed check doesn't block, as Windows Update still refuses an install
  that truly needs a restart.
- **Download everything before installing anything**, so a cancel or failed download never leaves a half-installed
  batch. One update's failure, even an exception, never stops the others.
- **Never abort a started download or install**; it could leave a driver half-installed. Cancel works between steps
  only, and the window won't close mid-install.
- **No automatic rollback.** Results are per driver; undoing is the user's choice. A restore force-installs the backup
  (`INSTALLFLAG_FORCE`, non-interactive), deletes nothing, then re-reads the device to report what it really uses.
- **Elevation:** `app.manifest` requires administrator (driver installs, restore points and exports need it); the app
  never elevates itself. Setup is per-machine and launches the app `runascurrentuser` to avoid a second UAC prompt.
- Uninstall keeps logs and backups unless the user says Yes (default No): backups are the way back.

## Decisions to keep

- **Two names, on purpose.** Users see DriverHaven; code keeps `DriverUpdater.*` (solution, projects, namespaces), as
  the README and csproj say. Don't rename the code. The user-facing name lives only in `ProductInfo.Name` and the App
  csproj's `AssemblyName`/`Product`. `ProductInfo.Name` also names the ProgramData folder, restore points and the
  Windows Update `ClientApplicationID` shown in Update history, so changing it splits all three.
- MIT licence (`LICENSE`). The self-contained exe bundles .NET, WPF and the NuGet packages, so
  `THIRD-PARTY-NOTICES.txt` lists them with their licence texts; the installer copies it and `LICENSE.txt`, and
  every release attaches it. Update its versions table when packages or the .NET version change.
- No in-app updater: users get the setup or portable exe from GitHub releases.
- Hiding an update sets `IsHidden` in Windows Update itself, so Windows stops offering it too.
- Logs (`%ProgramData%\DriverHaven\Logs`, daily, 14 kept) record every command and HRESULT; the README sends users
  there for error codes.

## Style

Comments and user-facing text are plain and explain why. When a step stops early, say that nothing was changed.
Test names are sentences (`Backup_write_failure_installs_nothing`). Keep the README in step with behaviour.
