---
name: android-tv-setup
description: Debloats an Android TV or Google TV reversibly over Wi-Fi ADB with CleanYourTV and a coding agent, replaces the stock launcher with the open-source Couch TV home screen and phone remote, and plays public live TV channels in VLC via the iptv-org playlist. Use when the user says their Android TV, Google TV or Fire TV is slow, laggy or full of ads and preinstalled apps, wants to disable TV bloatware or telemetry, wants a different TV home screen or launcher, wants to control the TV from a phone, or wants free live TV or news channels in VLC. For slow home Wi-Fi or router settings, see home-wifi-diagnosis; for Windows PC debloating, see windows-dev-setup.
---

# Android TV Debloat, Launcher, and Live TV

Stock Android TV and Google TV home screens are often slow and full of ads and preinstalled apps. A coding agent driving ADB over Wi-Fi can disable that bloat reversibly, an open-source launcher can replace the home screen, and VLC can play public live TV without extra apps. The outcome is a faster TV with a saved rollback list.

## When to use / when not to

**Use when:**
- An Android TV or Google TV is slow or full of ads and preinstalled bloat.
- Setting up an open-source custom TV home screen and phone remote (`couch-tv`).
- Watching public live news/TV streams in VLC (`iptv-org/iptv`).

**Do not use when:**
- The TV is a Roku, Samsung Tizen, LG webOS, Vizio or Hisense VIDAA and you want ADB debloating: none expose Android ADB (only Couch TV's computer-bridge mode supports Samsung/LG).
- Streaming stutters because of the network itself (see `home-wifi-diagnosis`).

## Steps

### 1. Enable debugging on the TV

In Settings, find **About** (often under **Device Preferences** or **System**; menus vary by maker) → select **Build** (or "Android TV OS build") 7 times → open **Developer options** → enable **USB debugging** (and **Network/Wireless debugging** if shown). Keep the computer and TV on the same Wi-Fi.

Enabling network ADB lets any device on your network that you authorise control the TV, so turn it off when done.

### 2. Debloat safely with CleanYourTV (`Gathin23/cleanyourtv`)

Before installing, check the official repo or docs and get the user's OK.

**What it changes:** disables (not uninstalls) manufacturer apps and ad and telemetry services with `pm disable-user`, and optionally installs a custom launcher.

1. **Clone and inspect:**
   ```bash
   git clone https://github.com/Gathin23/cleanyourtv.git
   cd cleanyourtv
   ```
   *(Compiling the included Apple TV-style launcher requires Python 3, JDK 17–22, and Android SDK platform/build-tools 34, or Docker.)*
2. **Read-only first:** have the agent list the installed packages and the current home app and save that list before it disables anything; review the proposed disable list with the user.
3. **Run via agent:** open the folder in Claude Code (or Codex / Gemini CLI), paste `PROMPT.md` with your exact TV model, approve the **"Allow USB debugging?"** prompt on the TV screen, and answer the assistant's checklist (apps to keep, dock layout, voice assistant, Chromecast, updates). Approve each command it proposes.
4. **Rollback:** the workflow records your package list first, only uses reversible `pm disable-user`, and will not disable the only Home app. To revert, run the repo's `tools/restore.sh` (or `tools/restore.ps1` on Windows) with the saved list; after a TV firmware update, `tools/check.py` shows what was re-enabled. Turn off network ADB when done.

### 3. Install the Couch TV home screen and phone remote (`Seagey/couch-tv`)

Choose a deployment mode first:
- **Option A (TV only):** replaces the TV home screen; no computer needed after setup.
- **Option B (Computer bridge):** an always-on computer runs a small Python bridge serving the home screen and phone remote (required for Samsung Tizen / LG webOS, and for the Fire TV phone remote).
- **Option C (All on TV):** home screen and phone remote run together on Android TV / Google TV.

Before installing, check the official repo or docs and get the user's OK.

**What it changes:** installs an app that becomes the TV's home screen; the stock home stays installed and the SETUP guide's undo section puts it back.

1. Enable Developer options and USB/network debugging on the TV (Step 1).
2. Install via the guided web/desktop setup at `https://couchtv.joshuaseage.com/get` (or open the cloned `Seagey/couch-tv` repo in Claude Code; its `AGENTS.md` will not modify the TV until you confirm), **or** run manually with `couch-tv-home.apk` from GitHub Releases:
   ```bash
   TV_IP=<tv-ip-address> APK=couch-tv-home.apk sh tv-home/tools/apply.sh
   ```
3. **Lock down privacy and remote access:**
   - Enable opt-in `PRIVACY=1` to disable known ad/telemetry packages (reversible; does not claim to stop all OEM tracking).
   - Set a `pairing_key` immediately: by default the phone remote has no password, so anyone on your Wi-Fi can control the TV. Never expose port `5400` to the internet.
   - Optional AI remote control is off by default; enabling it invokes local `claude -p` using your Claude plan (stripping API keys so it does not bill an API).

### 4. Watch public live TV in VLC (`iptv-org/iptv`)

1. Open **VLC Media Player** → **Media** → **Open Network Stream** (`Ctrl+N` / `Cmd+N`).
2. Paste the main playlist URL (or pick a country/category playlist from `PLAYLISTS.md` in `iptv-org/iptv`):
   ```text
   https://iptv-org.github.io/iptv/index.m3u
   ```
3. Click **Play** and browse channels in VLC's playlist view.

## Options compared

| Tool | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| `cleanyourtv` | Reversible ADB debloating + custom Apple TV-style launcher | Removing OEM bloat/ads on Android TV / Google TV (debloat-only on Fire TV) | [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv) |
| `couch-tv` | Time/weather-aware TV home screen + phone remote | Replacing a cluttered launcher or adding a web/AI phone remote (even on LG/Samsung via Option B) | [Seagey/couch-tv](https://github.com/Seagey/couch-tv) |
| `iptv-org/iptv` | Curated M3U index of publicly available live TV streams | Free live news/TV playback inside VLC | [iptv-org/iptv](https://github.com/iptv-org/iptv) |

## Caveats

- **Compatibility (as of 2026-12-06):** Roku is unsupported by both `cleanyourtv` and `couch-tv`. Samsung, LG, Vizio and Hisense VIDAA lack ADB for `cleanyourtv` (some China-market TCL sets also block custom launchers). Fire OS 6–8 has partial support in `couch-tv` (the Home button needs extra steps).
- **IPTV availability and legality (as of 2026-12-06):** `iptv-org/iptv` stores links rather than video files and honors takedown requests, but stream uptime varies and regional licensing is not guaranteed; check local copyright rules.

## Credits

- Debloating & restyling Android TV: video by @ikevinadams (https://www.instagram.com/reel/Dey7OjuJ7pF/); repo: [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv).
- Couch TV home screen and phone remote: video by @joshuaseage (https://www.instagram.com/reel/DfoWhesE3qk/); repo & docs: [Seagey/couch-tv](https://github.com/Seagey/couch-tv), [SETUP.md](https://github.com/Seagey/couch-tv/blob/main/docs/SETUP.md), [PRIVACY.md](https://github.com/Seagey/couch-tv/blob/main/docs/PRIVACY.md).
- Live TV in VLC: video by @aru_code (https://www.instagram.com/reel/DSaEynGDy2A/); repo: [iptv-org/iptv](https://github.com/iptv-org/iptv).
