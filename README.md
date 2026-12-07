![FSR Alt-Tab Workaround title artwork](oblivion-fsr-title-v1.1.png)

# FSR Alt-Tab Workaround installer 1.2

Source for DeadeyeDuncan1337's [Oblivion Remastered mod 5643](https://www.nexusmods.com/oblivionremastered/mods/5643): a small Windows installer that applies, and can remove, two Engine.ini settings for the FSR alt-tab issue.

![Platform: Windows](https://img.shields.io/badge/platform-Windows-blue)

> [!IMPORTANT]
> These C# files are the historical **v1.2 installer source**. The current Nexus **v1.3 Manual Edition**, uploaded September 19, 2026, is text-only and contains no executable or script. This repository does not release a new installer.

## Features

- **Two settings only**: sets `r.FidelityFX.FI.OverrideSwapChainDX12=0` and `vts.ToggleFSR3OnPauseMenu=1` in `[SystemSettings]`.
- **Finds Engine.ini**: checks the Windows and WinGDK config folders under Documents, with a Browse button as fallback.
- **Backup first**: saves an original backup and an XML recovery record next to Engine.ini.
- **Safe writes**: writes through a temporary file and `File.Replace`, keeping the file's encoding (including UTF-16).
- **Clean removal**: restores the previous key lines, keeps unrelated edits, and leaves backups in place.
- **Refuses risky changes**: stops if Oblivion is running, the file is read-only, or the two settings changed since install.
- **Nothing hidden**: no network calls, registry edits, DLL injection, startup entries or elevation request.
- **No dependencies**: builds with the .NET Framework 4.x C# compiler; no NuGet packages or downloads.

## Quick start

### Current manual release (v1.3)

1. Close the game.
2. Add these lines to your Engine.ini, as given in the [v1.3 description](https://www.nexusmods.com/oblivionremastered/mods/5643?tab=description):

   ```ini
   [SystemSettings]
   r.FidelityFX.FI.OverrideSwapChainDX12=0
   vts.ToggleFSR3OnPauseMenu=0
   ```

3. Restart the game. Confirm the configuration your edition actually uses; values in a file alone do not prove in-game effectiveness.

The [v1.3 manual file](https://www.nexusmods.com/oblivionremastered/mods/5643?tab=files&file_id=23734) is separate from this repository's installer source.

### Build the v1.2 installer from source

1. Use 64-bit Windows with the .NET Framework 4.x C# compiler installed.
2. Open Command Prompt in this directory and run `build.cmd`. It produces `Apply FSR Fix.exe`.
3. Run `test.cmd` to build and run the tests against temporary Engine.ini fixtures.

## Settings

| Setting | v1.2 installer | v1.3 manual | What it does |
|---|---|---|---|
| `r.FidelityFX.FI.OverrideSwapChainDX12` | `0` | `0` | Disables the native AMD swap chain |
| `vts.ToggleFSR3OnPauseMenu` | `1` | `0` | Menu recovery; off in v1.3 to avoid menu-exit lag |

- Disabling the native AMD swap chain can reduce smoothness. This workaround is a tradeoff, not a general performance improvement.
- Only one Steam setup was tested in-game. WinGDK/Game Pass and third-party frame-generation combinations remain unverified.

### Upgrading from the v1.2 installer

- **Do not rerun the v1.2 installer** to get the manual settings: it writes `vts.ToggleFSR3OnPauseMenu=1`.
- If you manually change an installer-managed file to `0`, the old Remove operation may refuse because the recorded values changed.
- Keep the original backup and recovery record; do not delete them to force an operation.
- A manual-only install has no installer recovery record. Restore prior values from your own backup.

## More documentation

- [Installer behavior, build and tests](docs/installer-v1.2.md): review scope, exact compile command, test coverage.
- [Reported limitations and v1.2 archive history](docs/reports-and-archive.md): open gameplay reports, original ZIP SHA-256 and VirusTotal result.

## Credits

- **DeadeyeDuncan1337** — mod author, project direction, in-game testing, feedback, and publishing.
- **OpenAI Codex (AI assistant)** — assistance investigating the workaround, implementing the installer and tests, writing documentation, and creating the page artwork.
