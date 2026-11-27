---
title: Removing bloatware from Windows 11 with Win11Debloat
summary: A walkthrough of downloading the open-source Win11Debloat script from GitHub and running it as administrator, with a restore point, to strip preinstalled apps from Windows 11.
tags: [windows-11, debloat, powershell, github, privacy, pc-setup]
source_url: https://www.instagram.com/reel/DL8a7mNMNOO/
author: "@cloudious7"
posted: 2025-07-10
use_when: setting up or cleaning a fresh Windows 11 install; PC feels cluttered with preinstalled apps, telemetry or ads; reinstalling Windows
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
The creator shows how to run the GitHub project "Win11Debloat" (by Raphire) to remove preinstalled Windows 11 apps. You download the zip, extract it, run the batch file as administrator, pick the default mode and let it create a restore point first. He says a fresh Windows 11 install is the recommended starting point and warns to do your own research before running it.

## Key points
- Find it by searching "Win 11 debloat"; the repo is Raphire / Win11Debloat on GitHub.
- Disclaimer from the creator: he does not advise running it without your own research first.
- Steps shown:
  1. On the GitHub page click Code, then Download ZIP.
  2. In File Explorer open Downloads, right-click the zip, Extract all, Extract.
  3. Right-click the run file and choose Run as administrator.
  4. Windows SmartScreen shows "Windows protected your PC": click More info, then Run anyway.
  5. Enter `1` for the default mode and press Enter.
  6. Read the list of changes if you want, press Enter to continue.
  7. When asked to create a restore point, press `Y` then Enter (he calls it a good call).
  8. When it finishes, press any key to exit.
- On-screen text says a fresh install of Windows 11 is recommended.

## Details
**Tools & links mentioned**
- GitHub: Raphire/Win11Debloat (https://github.com/Raphire/Win11Debloat)

**How to apply**
1. Read the project's README and the list of what default mode changes before running.
2. Let it create the restore point.
3. Reboot and check that the apps you rely on are still present.

Note: the reel does not list which apps or settings the default mode removes.

## Filled in from research
From the project's GitHub page ([Raphire/Win11Debloat](https://github.com/Raphire/Win11Debloat)):
- It is a lightweight PowerShell script for Windows 10 and 11, no install needed. It removes preinstalled apps, disables telemetry and suggested content, and offers other tweaks (disabling Copilot/Recall and other AI features, Start menu, taskbar, File Explorer, appearance and more).
- Run methods: a one-line PowerShell command shown in the README, the ZIP + `Run.bat` route used in the reel, or an advanced route running `Win11Debloat.ps1` from an admin PowerShell. Check the README for the current exact command rather than copying one from a video.
- The README says changes can be reverted and most removed apps can be reinstalled from the Microsoft Store, but it also says the script may break OS functionality and is used at your own risk.

## Review 2026-11-27
- Download route: the README's "traditional method" now points to the latest release on the Releases page, not Code > Download ZIP. Extract it and double-click `Run.bat`, then accept the UAC prompt.
- The README's quick method is a one-line PowerShell command, `& ([scriptblock]::Create((irm "https://debloat.raphi.re/")))`, which downloads and starts the script.
- The on-screen menu may differ from the reel's "enter 1 for default mode"; follow the current on-screen instructions.
- Repo is active (about 64k stars, MIT, commits Nov 2026). Source: [Raphire/Win11Debloat README](https://github.com/Raphire/Win11Debloat).
