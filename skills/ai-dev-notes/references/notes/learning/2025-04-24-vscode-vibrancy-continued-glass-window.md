---
title: Make VS Code translucent with the Vibrancy Continued extension
summary: Install the "Vibrancy Continued" extension in VS Code to get a blurred, glossy, transparent editor window instead of a plain dark one.
tags: [vscode, vibrancy, theme, windows, editor-customisation]
source_url: https://www.instagram.com/reel/DI0kFKERqCX/
author: "@geek_updates"
posted: 2025-04-24
use_when: customising how VS Code looks; setting up a new coding environment on Windows; wanting a transparent or glass editor window
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
A before-and-after of VS Code turned from a black screen into a blurry, glossy, transparent window. The fix is one extension: search "vibrancy" in the Extensions view and install "Vibrancy Continued". The reel gives no setup beyond the install.

## Key points
- Open VS Code, go to Extensions, search for "vibrancy".
- Install **Vibrancy Continued** (on-screen: publisher illixion, about 318K installs; the older "Vibrancy" by eyhn is shown crossed out with a warning icon).
- The result shows the desktop wallpaper blurred through the editor.

## Details
**Tools & links mentioned**
- Vibrancy Continued (VS Code Marketplace), github.com/illixion/vscode-vibrancy-continued

**How to apply**
1. Install the extension.
2. Do the activation step below, which the reel skips.

## Filled in from research
From the project README: after installing, press F1, run "Reload Vibrancy", and restart VS Code when asked. Repeat this after each VS Code update. Needs Windows 10 or 11 and VS Code 1.95 or newer (Mica effects only on Windows 11). To turn it off, F1 then "Disable Vibrancy" and restart. A "your installation appears to be corrupt" or "[Unsupported]" warning can appear; the README says it is safe to dismiss. The extension patches VS Code files, so a restore script exists if the editor will not start. Source: [vscode-vibrancy-continued](https://github.com/illixion/vscode-vibrancy-continued).

## Review 2026-11-27
- It is not Windows-only. The README now lists macOS, Windows 10/11 (x64 and ARM64) and Linux (transparency only; blur needs a compositor), plus VSCodium, Cursor and other VS Code-based editors. VS Code 1.95 or newer is still the minimum.
- The "installation appears to be corrupt" / "[Unsupported]" warning is now suppressed by default: the extension updates VS Code's stored checksum when it patches the file (there is a setting to turn this off).
- Restore scripts for an editor that will not start are in the README (`restore.ps1` for Windows, `restore.sh` for macOS/Linux).
- Source: [vscode-vibrancy-continued README](https://github.com/illixion/vscode-vibrancy-continued) (active, last commit Nov 2026).
