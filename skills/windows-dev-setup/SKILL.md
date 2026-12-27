---
name: windows-dev-setup
description: Cleans, inspects and customizes a Windows 10 or 11 developer workstation with Win11Debloat (bloatware, telemetry, Copilot/Recall; restore point first), System Informer, Process Explorer or Argus (30-day usage history), Kudu (junk files, drivers), rustyfiles (File Explorer replacement), Seelen UI and the VS Code Vibrancy Continued extension. Use when the user is setting up a fresh Windows PC and asks to "remove bloatware" or "debloat Windows", gets "file is in use by another program" and needs to find the locking process, wants a better Task Manager, asks what slowed the PC earlier, wants a faster File Explorer, wants a custom dock, top bar or tiling windows, or wants glass, acrylic or Mica transparency in VS Code or Cursor. For Wi-Fi or router tuning, see home-wifi-diagnosis; for Android TV debloating, see android-tv-setup.
---

# Windows Developer Machine Setup and Utilities

Prepare a clean, debuggable Windows 10/11 development environment without breaking system stability: strip preinstalled clutter with a restore point via `Win11Debloat`, replace Task Manager with `Process Explorer` or `System Informer` for file-lock and command-line inspection, optionally restyle the desktop with `Seelen UI`, and enable acrylic/Mica translucency in VS Code or Cursor with `Vibrancy Continued`.

## When to use / when not to

**Use when:**
- Configuring a fresh Windows 11 installation and wanting to remove preinstalled apps, telemetry, Bing search integration, or Copilot/Recall clutter.
- Diagnosing `"file in use by another program"` lock errors, inspecting full process command lines, checking per-process network connections, or checking component temperatures.
- Finding out what was busy when the PC lagged earlier, cleaning junk files, updating drivers, or replacing a slow File Explorer.
- Customizing the Windows 10/11 desktop with a dock, top status bar, widgets, or tiling window management.
- Adding glass, acrylic, or Mica translucency to VS Code, VSCodium, or Cursor.

**Do not use when:**
- Tuning Wi-Fi adapters or router settings (`home-wifi-diagnosis`).
- Configuring Claude Code plugins and `.claude/` kits (`coding-agent-bootstrap`).

## Steps

Before installing, check the official repo or docs and get the user's OK.

### 1. Debloat a fresh Windows 10/11 install safely (`Win11Debloat`)

**What it changes:** removes preinstalled Store apps and changes registry and policy settings (telemetry, suggestions and ads, Bing in search, Copilot/Recall and other AI features, Start menu, taskbar, File Explorer). The project says changes can be reverted ([wiki: Reverting Changes](https://github.com/Raphire/Win11Debloat/wiki/Reverting-Changes)) and most apps reinstalled from the Store, but it may break OS features; use at your own risk.

1. **Diagnose first (read-only):** list what is installed so you can compare afterwards, and confirm System Protection is on for C: (restore points fail silently without it):

```powershell
Get-AppxPackage | Select-Object Name | Sort-Object Name > "$env:USERPROFILE\Desktop\apps-before.txt"
Get-ComputerRestorePoint   # needs an elevated PowerShell; an error or empty list may mean protection is off
```

2. Back up anything important, and read the current options and default removal list in [Raphire/Win11Debloat](https://github.com/Raphire/Win11Debloat) and its [command-line parameters](https://github.com/Raphire/Win11Debloat/wiki/Command%E2%80%90line-Interface#parameters). Show the user what will change and get their OK.
3. **Quick method** — in PowerShell, run the README's launcher (it downloads and starts the script; follow the on-screen prompts and accept the restore point). Flags shown are from the script's parameter list as of 2026-12-06:

```powershell
# Interactive GUI / menu launch
& ([scriptblock]::Create((irm "https://debloat.raphi.re/")))

# Non-interactive default setup with a System Restore point
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -Silent -CreateRestorePoint -RunDefaults

# Apply default privacy/UI tweaks without removing preinstalled apps
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -Silent -CreateRestorePoint -RunDefaultsLite
```

Other flags include `-CLI`, `-DisableTelemetry`, `-DisableBing`, `-DisableSuggestions`, `-RemoveApps`, `-RunSavedSettings` and `-Config <PATH>`; check the wiki for what each does before using it.
4. **Traditional method** — download the latest release `.zip` from [Releases](https://github.com/Raphire/Win11Debloat/releases/latest), extract it, double-click `Run.bat`, accept the UAC prompt and follow the on-screen menu, choosing to create a restore point when offered.
5. Reboot and check that the apps and features you rely on still work; compare against `apps-before.txt`.

### 2. Install a Task Manager replacement for debugging (`Process Explorer` or `System Informer`)

Pick **Process Explorer** for a Microsoft-signed Sysinternals utility (Windows 11+), or **System Informer** for open-source MIT monitoring with deeper graphs and temperature readouts (Windows 10+).

```powershell
# Microsoft Sysinternals Process Explorer
winget install --id=Microsoft.Sysinternals.ProcessExplorer -e

# System Informer (stable)
winget install --id=WinsiderSS.SystemInformer -e
```

Portable archives are also available directly from [Microsoft Learn: Process Explorer](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer) and [systeminformer.com](https://systeminformer.com/).

- **Unlock a file or folder**: press `Ctrl+F` (Find Handle or DLL), enter the filename or folder path, locate the owning process, and close the handle or end the process.
- **Inspect command lines and network activity**: open a process's properties (or add the **Command Line** column) to view full startup arguments, stack traces, and active network connections.
- **Replace `Ctrl+Shift+Esc`**: in Process Explorer choose **Options > Replace Task Manager** (System Informer provides an equivalent option in its settings).

### 3. Customize the Windows desktop shell (`Seelen UI`, optional)

Install on Windows 10 or 11 via `winget`, Microsoft Store (`Seelen UI`, publisher `Seelen`), or the `.exe`/`.msix` installer from [eythaann/Seelen-UI Releases](https://github.com/eythaann/Seelen-UI/releases) (the `.exe` provides in-app update prompts):

```powershell
winget install --id Seelen.SeelenUI
```

Configure a custom dock, macOS-style top bar, flyouts, virtual desktops, tiling window manager, and CSS/JSON themes or widgets using the in-app resource browser and [seelen.io](https://seelen.io).

### 4. Add glass or Mica translucency to VS Code / Cursor (`Vibrancy Continued`)

Works on VS Code 1.95+, VSCodium, and Cursor on Windows 10/11 (x64 & ARM64), macOS, and Linux (blur on Linux depends on the compositor). It patches editor files, so tell the user before enabling it.

1. Install the extension:

```bash
code --install-extension illixion.vscode-vibrancy-continued
```

   (Cursor and VSCodium install from [Open VSX](https://open-vsx.org/extension/illixion/vscode-vibrancy-continued).)
2. Press `F1` (or `Ctrl+Shift+P`), run **`Reload Vibrancy`**, and restart the editor when prompted. **Re-run `Reload Vibrancy` after every VS Code update.**
3. Tune effects in `settings.json` (`"mica"` and `"tabbed"` are Windows 11-only and sample the wallpaper, falling back to acrylic on Windows 10; `"acrylic"` blurs windows behind the editor):

```json
{
  "vscode_vibrancy.type": "acrylic",
  "vscode_vibrancy.opacity": 0.9,
  "vscode_vibrancy.windowMode": "auto",
  "vscode_vibrancy.fixChecksums": true
}
```

4. **Turn off or recover**: press `F1` and run **`Disable Vibrancy`**, then restart. If the editor will not start after enabling it, close it and run the README's restore script (it puts back the original files Vibrancy saved; review the script first), then start the editor and run **`Disable Vibrancy`**:

```powershell
# Windows (as administrator if the editor is installed for all users); add -Filter Cursor to restore one editor
irm https://raw.githubusercontent.com/illixion/vscode-vibrancy-continued/main/scripts/restore.ps1 | iex
```
```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/illixion/vscode-vibrancy-continued/main/scripts/restore.sh | bash
```

### 5. Look back at a slowdown (`Argus`)

Use this when the lag is already over; the tools in step 2 mainly show what is happening now. Needs Windows 10 22H2 or later.

```powershell
winget install --id Ray-lea.Argus -e
```

1. Leave it running in the tray. It records only while it runs and keeps 30 days by default.
2. After the next slowdown, open **History**, pick a time range and click that moment on the chart to list the busiest processes.
3. Treat the result as a clue, not a crash diagnosis. For a program that keeps hogging the CPU, add a rule that sets its priority or Efficiency mode at every start, or disable it under startup apps.

### 6. Clean junk files and update drivers (`Kudu`, optional)

```powershell
winget install --id AdventDevelopmentInc.Kudu -e
```

Create a restore point first. Scan, read the list and deselect anything unfamiliar before deleting. Update drivers a few at a time so a bad one is easy to spot, and leave working drivers alone unless there is a reason to change them.

### 7. Replace File Explorer (`rustyfiles`, optional)

Download only from [gelenmedya/rustyfiles Releases](https://github.com/gelenmedya/rustyfiles/releases) or the project's [Scoop bucket](https://github.com/gelenmedya/scoop-rustyfiles). Try it alongside File Explorer before making it the default file manager. If Microsoft Defender flags the download, stop and let the user decide (see Caveats); do not turn Defender off.

## Options compared

| Tool | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| `Win11Debloat` | PowerShell script to remove Win 10/11 bloat & telemetry (MIT) | Setting up or cleaning a fresh Windows 10/11 machine | [Raphire/Win11Debloat](https://github.com/Raphire/Win11Debloat) |
| `Process Explorer` | Microsoft Sysinternals process, handle, and DLL inspector | Lightweight signed Windows 11+ debugging & handle search | [Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer) |
| `System Informer` | Open-source process, network, service & temp monitor (MIT) | Windows 10+ or needing deeper telemetry and graphs | [winsiderss/systeminformer](https://github.com/winsiderss/systeminformer) |
| `Argus` | Task manager with 30-day resource history (AGPL-3.0) | Finding what was busy at an earlier moment | [Ray-lea/Argus](https://github.com/Ray-lea/Argus) |
| `Kudu` | Junk cleaner, driver and software updater (MIT) | Reviewed clean-up without ads or bundled software | [AdventDevInc/kudu](https://github.com/AdventDevInc/kudu) |
| `rustyfiles` | Fast file manager with tabs and dual panes (MIT) | Very large folders, mainly on Windows 11 | [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) |
| `Seelen UI` | Customizable Windows dock, top bar, tiling & widgets (AGPL-3.0) | Replacing the default taskbar with a themed desktop shell | [eythaann/Seelen-UI](https://github.com/eythaann/Seelen-UI) |
| `Vibrancy Continued` | Glass, acrylic, and Mica window effects for VS Code 1.95+ | Adding translucent styling to VS Code, VSCodium, or Cursor | [illixion/vscode-vibrancy-continued](https://github.com/illixion/vscode-vibrancy-continued) |

## Caveats

- **Win11Debloat system risk (as of 2026-12-06)**: the project notes it can break OS functionality and is used at your own risk. Always create a restore point first, and follow the current README/on-screen prompts rather than older video menu numbers (`"enter 1 for default mode"` may differ). Most removed Store apps can be reinstalled from the Microsoft Store. On managed or work machines, check with IT before running it.
- **Process Explorer OS requirement & download safety (as of 2026-11-27)**: Microsoft Learn lists **Windows 11 or newer** for current Process Explorer builds; use System Informer on Windows 10. Download only from official Microsoft, `systeminformer.com`, or `winget` sources—never third-party mirrors.
- **VS Code file patching (as of 2026-11-27)**: `Vibrancy Continued` modifies core editor files. `vscode_vibrancy.fixChecksums` suppresses the `"installation appears to be corrupt"` / `[Unsupported]` notice by default, but updates overwrite patches and require running **`Reload Vibrancy`** again.
- **Seelen UI update lag & theme catalog (as of 2026-11-27)**: `winget` updates carry a 1–3 business day review window (`winget-pkgs`). The GitHub README does not document a standalone theme URL; themes and widgets are fetched through the app's resource menu and [seelen.io](https://seelen.io).
- **rustyfiles is unsigned (as of 2026-12-27)**: the README says Defender may report it as a trojan, calls this a false positive, and says a code-signing certificate is still pending. It also warns of copycat sites (rustyfiles.org is not the project's) and that any message asking the user to paste a PowerShell command to install it is malware. It is tested less on Windows 10. Its speed figures are the project's own.
- **Kudu deletes files by design (as of 2026-12-27)**: the project accepts no liability for data loss, so review every list first.
- **Argus portable build (as of 2026-12-27)**: use the installed version if you enable its privileged service; the docs warn of a privilege-escalation risk when the portable file sits in a user-writable folder.

## Credits

- VS Code Vibrancy Continued: video by `@geek_updates` (https://www.instagram.com/reel/DI0kFKERqCX/); docs: [illixion/vscode-vibrancy-continued](https://github.com/illixion/vscode-vibrancy-continued)
- System Informer and Process Explorer: video by `@ufd_tech` (https://www.instagram.com/reel/DKdva77sShV/); docs: [winsiderss/systeminformer](https://github.com/winsiderss/systeminformer), [systeminformer.com](https://systeminformer.com/), [Microsoft Learn: Process Explorer](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer)
- Seelen UI desktop customizer: video by `@marcustechnology` (https://www.instagram.com/reel/DKkZYV3IkyO/); docs: [eythaann/Seelen-UI](https://github.com/eythaann/Seelen-UI), [seelen.io](https://seelen.io)
- Win11Debloat: video by `@cloudious7` (https://www.instagram.com/reel/DL8a7mNMNOO/); docs: [Raphire/Win11Debloat](https://github.com/Raphire/Win11Debloat)
- Argus, Kudu and rustyfiles: video by `@byvtsa` (https://www.instagram.com/reel/DhCd8qAoPvf/); docs: [Ray-lea/Argus](https://github.com/Ray-lea/Argus), [AdventDevInc/kudu](https://github.com/AdventDevInc/kudu), [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles)
