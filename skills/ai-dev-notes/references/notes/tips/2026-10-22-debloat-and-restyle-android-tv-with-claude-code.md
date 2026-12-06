---
title: Debloating and restyling an Android TV with Claude Code
summary: A designer used Claude Code plus a GitHub repo and prompt to clean up his Android TV over Wi-Fi, then vibe-coded a custom home screen, a mood-based movie picker and a Doctor Doom chess game on top.
tags: [claude-code, android-tv, adb, debloat, vibe-coding, cleanyourtv]
source_url: https://www.instagram.com/reel/Dey7OjuJ7pF/
author: "@ikevinadams"
posted: 2026-10-22
use_when: the Android TV or Google TV is slow, full of ads or preinstalled apps; wanting a custom TV launcher; looking for fun vibe-coding projects with Claude Code
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
The creator says he "hacked" his Android TV with Claude Code: a GitHub repo supplies a starter prompt that cleans out bloat, and then he kept going with custom home screen tiles, widgets and games. His full breakdown and prompts sit behind a link in his bio.

## Key points
- **Prep on the TV:** turn on Developer options and USB debugging in the TV settings (the reel shows the "More settings" screen with Developer options at the bottom).
- **Prep on the computer:** laptop and TV must be on the same Wi-Fi.
- **Core step:** open Claude Code, paste the prompt from the GitHub repo he found, and let it run. Result described as a "super clean and smooth" TV.
- **Customising the home screen (vibe-coded):** witty captions, a weather widget, a "My Shows" section with tiles for favourite shows and films (Netflix, Prime Video, JioHotstar and PS5 shortcuts are visible). He made a base layout in Photoshop first so the tiles were not random.
- **Character touches:** themed tiles for favourite characters, e.g. The Flash, Spider-Man, Red John's smiley face.
- **Mood picker:** an interactive screen where you choose a vibe or genre and it picks one of his favourite films.
- **Chess game:** a Doctor Doom themed chess game in which every piece is a Marvel character.
- Creator says the original "deep load" prompt and the guides are in his bio. Commenter suggestions in the thread: ask Claude to find the TV over Wi-Fi, describe what you want and show an example.

## Details
**Tools & links mentioned**
- Claude Code
- A GitHub repo plus prompt (not named in the reel; identified under research)
- Photoshop (for the tile layout mock-up)

**How to apply**
1. Enable Developer options and USB debugging on the TV.
2. Put computer and TV on the same network.
3. Run the repo's prompt in Claude Code and approve the debugging prompt on the TV.
4. Then iterate with your own prompts for launcher styling and small apps.

Caveats from commenters: take a backup first, and check that the changes are reversible before running it (the repo says they are; see below).

## Filled in from research
The reel never names the repo, but the headline match is CleanYourTV. Sources found by search: [CleanYourTV on GitHub](https://github.com/Gathin23/cleanyourtv), [DevelopersDigest guide](https://www.developersdigest.tech/blog/cleanyourtv-claude-code-debloat-android-tv-safe-guide-2026), [Android Authority coverage](https://www.androidauthority.com/android-tv-vibe-hacking-remove-ads-bloatware-3725338/). The repo README (fetched) says:

- It debloats Android TV and Google TV over Wi-Fi, no root or cable, and installs an Apple TV style launcher. It takes about fifteen minutes.
- Steps: tap Build seven times to enable Developer options, turn on USB debugging; on a computer on the same Wi-Fi clone the repo, open it in Claude Code (or Codex, Gemini CLI and others) and paste `PROMPT.md` with your TV model filled in; accept the debugging authorisation on the TV and answer the assistant's checklist (apps you use, dock layout, voice assistant, Chromecast, updates).
- Safety: it records the package list first, only runs `pm disable-user` (nothing is uninstalled), will not disable the only Home app, and `tools/restore.sh` reverts everything. Firmware updates can undo changes (`tools/check.py` compares). Turn off network ADB when finished.
- Support: full on Android TV / Google TV; Fire TV debloat only; Samsung, LG, Roku, Vizio and Hisense VIDAA are not supported (no ADB). Some China-market TCL sets refuse launchers.
- Licence: MIT. Another similar prompt repo seen in results: TV Detox (github.com/Ansub/tv-detox), not checked.
- Search results disagree on the repo's star count and say it was previously called tv-vibehack; check the current README before running anything, and review each command the agent proposes.

Not found: the creator's own custom home-screen and Doctor Doom chess prompts.

Related: [Couch TV](../ai/2026-11-12-couch-tv-open-source-tv-home-screen-and-phone-remote.md), an open-source replacement home screen and phone remote for Google TV and Android TV, also set up with Claude Code.
