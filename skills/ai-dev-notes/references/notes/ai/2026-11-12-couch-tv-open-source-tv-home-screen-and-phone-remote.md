---
title: Couch TV - a free open-source TV home screen and phone remote, set up with Claude Code
summary: Couch TV replaces the stock home screen on Google TV and Android TV (and works with limits on Fire TV, Samsung and LG) with scenes that follow the time of day and weather, a cleaner app row and a phone remote with optional Claude built in.
tags: [couch-tv, android-tv, google-tv, fire-tv, launcher, home-screen, claude-code, open-source, adb]
source_url: https://www.instagram.com/reel/DfoWhesE3qk/
author: "@joshuaseage"
posted: 2026-11-12
use_when: the TV home screen is full of ads or slow; wanting a custom TV launcher or a phone remote; looking for a Claude Code project for the TV
accuracy: verified
reviewed: 2026-12-06
---

## TL;DR
An update reel for Couch TV, a free, open-source home screen for TVs made by Joshua Seage and grown by its community. New: scenes that change with the time of day, rain on screen when it rains outside, new ways to arrange apps, more languages, and a phone remote that can act as an AI agent. He says it works on "nearly every" TV.

## Key points
- Scenes follow day and night; the weather scene rains when it is raining outside.
- Apps: every app on the TV can be moved between home, "More apps" and hidden, and reordered from the TV or the phone.
- Free and open source; the caption lists Google TV, Android TV, Fire TV, Samsung and LG.
- Link was gated behind "comment COUCH"; commenters posted the GitHub repo (below).

## Details
**Tools & links**
- Repo: [Seagey/couch-tv](https://github.com/Seagey/couch-tv) (MIT, about 1.9k stars, release 0.13.33 on 6 Dec 2026)
- Setup guide: couchtv.joshuaseage.com/get (linked from the repo's SETUP.md)

## Filled in from research
From the repo README, [SETUP.md](https://github.com/Seagey/couch-tv/blob/main/docs/SETUP.md) and [PRIVACY.md](https://github.com/Seagey/couch-tv/blob/main/docs/PRIVACY.md):
- **What it is:** "your own home screen and phone remote for the TV". It is an Android TV app that becomes the home screen; the stock Google TV home stays installed behind it, and an undo script restores it.
- **Three ways to run it:**
  - A) TV home screen only, no computer needed after setup.
  - B) "Computer bridge": home screen plus phone remote, served by a small Python service on a computer at home that stays on.
  - C) Everything on the TV itself (Android/Google TV).
- **Support:**
  - Google TV and Android TV are fully supported.
  - Fire TV works with limits (Fire OS 6-8; the Home button needs extra steps; the phone remote needs the computer bridge).
  - Samsung (Tizen) and LG (webOS) work only through option B, because they are not Android.
  - Roku support could not be confirmed, and commenters report it does not work.
- **Install:**
  - Easiest is the guide on the TV plus a phone, or the free Setup app for Mac or Windows.
  - By hand: turn on Developer options (press "Android TV OS build" seven times), turn on USB/network debugging, download `couch-tv-home.apk` from Releases, then run `TV_IP=<tv address> APK=couch-tv-home.apk sh tv-home/tools/apply.sh` (needs a bash-like shell).
  - You can also open the folder in Claude Code and say "set this up on my TV"; its AGENTS.md changes nothing on the TV until you agree.
- **AI in the remote:** optional and off by default. It calls your local Claude Code (`claude -p`) with your own Claude plan, so it needs a paid Claude plan; it strips any API key so it never bills the API.
- **Privacy:**
  - An opt-in `PRIVACY=1` mode disables known ad and tracking apps (reversible), but the docs say no tool can remove all tracking.
  - By default the phone remote has no password, so anyone on your Wi-Fi can control the TV; set a `pairing_key` and never expose port 5400 to the internet.

Related: [Debloating and restyling an Android TV with Claude Code](../tips/2026-10-22-debloat-and-restyle-android-tv-with-claude-code.md), which removes bloat with the cleanyourtv repo; Couch TV replaces the home screen instead. The two can be combined.
