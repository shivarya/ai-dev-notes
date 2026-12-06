---
name: device-and-wifi-tuning
description: Guides read-only Wi-Fi diagnosis and home-network tuning with a terminal agent (Claude Code, Codex), reversible Android TV / Google TV debloating over Wi-Fi ADB with CleanYourTV, the open-source Couch TV home screen and phone remote, and public live TV in VLC via the iptv-org playlist. Use when the user says "my Wi-Fi is slow", has lag or dropping video calls, asks which router channel or channel width to use, says their Android TV or Google TV is slow or full of ads, wants a different TV launcher or a phone remote, or wants free live TV channels in VLC. For Windows PC debloating and utilities, see windows-dev-setup.
---

# Device, Android TV, and Home Wi-Fi Tuning

Use terminal coding agents (Claude Code, Codex, Gemini CLI) for practical local hardware wins: isolating Wi-Fi latency and DNS bottlenecks without changing your ISP plan, reversibly debloating an Android TV over Wi-Fi ADB, replacing stock ad-heavy TV launchers with Couch TV, or loading public live TV playlists in VLC.

## When to use / when not to

**Use when:**
- Home Wi-Fi feels sluggish, link rates look low, or video calls stutter despite normal plan speeds.
- An Android TV or Google TV home screen is slow or full of ads and preinstalled bloat.
- Setting up an open-source custom TV home screen and phone remote (`couch-tv`).
- Watching public live news/TV streams in VLC without extra apps (`iptv-org/iptv`).

**Do not use when:**
- Expecting Wi-Fi tuning to raise your ISP or 5G cellular plan's raw ceiling (local tuning fixes link rate, DNS, and bufferbloat, not upstream bandwidth).
- Trying to debloat Roku, Samsung Tizen, LG webOS, Vizio, or Hisense VIDAA directly via ADB (none expose Android ADB; only Couch TV's computer-bridge mode supports Samsung/LG).

## Steps and decision rules

### 1. Diagnose and tune home Wi-Fi with a terminal agent

Follow Bruno Volpato's four-stage diagnostic structure (prompt below is our own wording of it). Diagnose first; change nothing until the user has seen the results. **Rules before running:** keep checks **read-only** first, avoid `sudo` unless you review the exact command, run ping/latency checks **separately** from speed/load tests so load latency does not pollute idle latency, and **never paste Wi-Fi passwords, router admin passwords, or your public IP** into a chat.

Run this prompt in Claude Code or Codex (on Windows the agent should use `netsh wlan show interfaces`, `netsh wlan show networks mode=bssid`, `tracert`, `Resolve-DnsName` and `Test-NetConnection` instead of macOS tools; `networkQuality` is macOS-only, so use a browser bufferbloat test or a CLI speed test there):

```text
Audit my home Wi-Fi and local network to find what makes it slow or unstable.
Keep commands read-only without sudo, and run each check sequentially—never run ping
at the same time as throughput tests so idle latency stays separate from loaded latency.

1. RF & AP link scan:
   Inspect active Wi-Fi standard (802.11ac/ax/be), band (2.4/5/6 GHz), channel,
   channel width (20/40/80/160 MHz), signal/noise (RSSI/SNR), MCS/link rate,
   interface packet errors, and neighboring network crowding.
2. Routing & hops:
   Run a 5-hop traceroute to separate local Wi-Fi delay from ISP delay; check for
   Double NAT (ISP modem and personal router both routing), VPNs, proxies, or recent drops.
3. DNS latency:
   Compare uncached DNS lookup time against 1.1.1.1, 8.8.8.8, and the local router.
4. Throughput & bufferbloat under load:
   Run `networkQuality -v` on macOS (or Windows/Linux equivalents) for download, upload,
   idle vs. loaded latency / responsiveness (RPM), and ECN/L4S status.

Summarize the exact baseline metrics, rank real issues by impact, and separate safe
computer fixes (e.g., DNS order) from router admin changes (80/160 MHz on 5/6 GHz,
Wi-Fi 6/OFDMA/WMM, disabling band steering if unstable, cleanest 2.4 GHz channel 1/6/11
and cleanest 5 GHz channel). After I apply changes, re-run the same tests and build
a Before vs. After table.
```

**Applying router changes (system-changing):** the user makes these in the router's admin page, not the agent. Before changing anything, screenshot or export the current router settings (many routers offer a config backup), change one setting at a time, re-test after each, and revert if devices drop. Do not give the agent the router password. If 160 MHz is unstable, go back to 80 MHz.

### 2. Debloat Android TV / Google TV safely (`Gathin23/cleanyourtv`)

Before installing, check the official repo or docs and get the user's OK.

**What it changes:** disables (not uninstalls) manufacturer apps, ad and telemetry services with `pm disable-user`, and optionally installs a custom launcher. Enabling network ADB lets any device on your network that you authorise control the TV, so turn it off when done.

1. **Enable debugging on the TV:** in Settings, find **About** (often under **Device Preferences** or **System**; menus vary by maker) → select **Build** (or "Android TV OS build") 7 times → open **Developer options** → enable **USB debugging** (and **Network/Wireless debugging** if shown). Keep computer and TV on the same Wi-Fi.
2. **Clone and inspect:**
   ```bash
   git clone https://github.com/Gathin23/cleanyourtv.git
   cd cleanyourtv
   ```
   *(Compiling the included Apple TV-style launcher requires Python 3, JDK 17–22, and Android SDK platform/build-tools 34, or Docker.)*
3. **Read-only first:** have the agent list the installed packages and the current home app and save that list before it disables anything; review the proposed disable list with the user.
4. **Run via agent:** open the folder in Claude Code (or Codex / Gemini CLI), paste `PROMPT.md` with your exact TV model, approve the **"Allow USB debugging?"** prompt on the TV screen, and answer the assistant's checklist (apps to keep, dock layout, voice assistant, Chromecast, updates). Approve each command it proposes.
5. **Safety & rollback:** the workflow records your package list first, only uses reversible `pm disable-user`, and will not disable the only Home app. To revert, run the repo's `tools/restore.sh` (or `tools/restore.ps1` on Windows) with the saved list; after a TV firmware update, `tools/check.py` shows what was re-enabled. **Turn off network ADB** when done.

### 3. Install Couch TV home screen and phone remote (`Seagey/couch-tv`)

Choose a deployment mode first:
- **Option A (TV only):** Replaces the TV home screen; no computer needed after setup.
- **Option B (Computer bridge):** Always-on computer runs a small Python bridge serving the home screen + phone remote (required for Samsung Tizen / LG webOS, and for Fire TV phone remote).
- **Option C (All on TV):** Home screen and phone remote run together on Android TV / Google TV.

Before installing, check the official repo or docs and get the user's OK.

**What it changes:** installs an app that becomes the TV's home screen; the stock home stays installed and the SETUP guide's undo section puts it back.

1. Enable Developer options and USB/network debugging on the TV (same as Step 2.1).
2. Install via the guided web/desktop setup at `https://couchtv.joshuaseage.com/get` (or open the cloned `Seagey/couch-tv` repo in Claude Code—its `AGENTS.md` will not modify the TV until you confirm), **or** run manually with `couch-tv-home.apk` from GitHub Releases:
   ```bash
   TV_IP=<tv-ip-address> APK=couch-tv-home.apk sh tv-home/tools/apply.sh
   ```
   *(The stock launcher stays installed behind it and can be restored with the repo's undo script.)*
3. **Lock down privacy and remote access:**
   - Enable opt-in `PRIVACY=1` to disable known ad/telemetry packages (reversible; does not claim to stop all OEM tracking).
   - Set a `pairing_key` immediately—by default the phone remote has no password, so anyone on your Wi-Fi can control the TV. **Never expose port `5400` to the internet.**
   - Optional AI remote control is off by default; enabling it invokes local `claude -p` using your Claude plan (stripping API keys so it does not bill an API).

### 4. Watch public live TV in VLC (`iptv-org/iptv`)

1. Open **VLC Media Player** → **Media** → **Open Network Stream** (shortcut `Ctrl+N` / `Cmd+N`).
2. Paste the main playlist URL (or pick a country/category playlist from `PLAYLISTS.md` in `iptv-org/iptv`):
   ```text
   https://iptv-org.github.io/iptv/index.m3u
   ```
3. Click **Play** and browse channels in VLC's playlist view.

## Options compared

| Tool / Method | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| Wi-Fi 4-stage audit prompt | Read-only RF, traceroute, DNS, and bufferbloat diagnosis | Diagnosing slow/unstable local Wi-Fi before changing router settings | [Bruno Volpato on X](https://x.com/brunovolpato/status/2124706066516885709) |
| `cleanyourtv` | Reversible ADB debloating + custom Apple TV-style launcher | Removing OEM bloat/ads on Android TV / Google TV (debloat-only on Fire TV) | [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv) |
| `couch-tv` | Time/weather-aware TV home screen + phone remote | Replacing cluttered launchers or adding a web/AI phone remote (even on LG/Samsung via Option B) | [Seagey/couch-tv](https://github.com/Seagey/couch-tv) |
| `iptv-org/iptv` | Curated M3U index of publicly available live TV streams | Free live news/TV playback inside VLC | [iptv-org/iptv](https://github.com/iptv-org/iptv) |

## Caveats

- **Wi-Fi gains are anecdotal (as of 2026-12-06):** Reported wins (e.g., 2x link rate, 28% lower idle latency, 19% faster DNS) reflect single setups; wider **160 MHz** channels can become unstable in crowded apartment buildings—drop back to **80 MHz** if devices disconnect. The original X thread required login to view verbatim, so the prompt above is written from the verified 4-stage structure.
- **TV compatibility limits (as of 2026-12-06):** Roku is unsupported by both `cleanyourtv` and `couch-tv`. Samsung, LG, Vizio, and Hisense VIDAA lack ADB for `cleanyourtv` (some China-market TCL sets also block custom launchers). Fire OS 6–8 has partial support in `couch-tv` (Home button requires extra steps).
- **IPTV availability and legality (as of 2026-12-06):** `iptv-org/iptv` stores links rather than video files and honors takedown requests, but stream uptime varies and regional licensing is not guaranteed—verify local copyright rules.

## Credits

- Couch TV home screen and phone remote: video by @joshuaseage (https://www.instagram.com/reel/DfoWhesE3qk/); repo & docs: [Seagey/couch-tv](https://github.com/Seagey/couch-tv), [SETUP.md](https://github.com/Seagey/couch-tv/blob/main/docs/SETUP.md), [PRIVACY.md](https://github.com/Seagey/couch-tv/blob/main/docs/PRIVACY.md).
- Agent Wi-Fi diagnosis & tuning: video by @sourcetms (https://www.instagram.com/reel/DgG1fBMjw_-/); primary thread: [Bruno Volpato on X](https://x.com/brunovolpato/status/2124706066516885709); coverage: [Tom's Guide](https://www.tomsguide.com/ai/i-asked-chatgpt-and-claude-to-speed-up-my-home-wi-fi-heres-which-one-actually-worked).
- Live TV in VLC: video by @aru_code (https://www.instagram.com/reel/DSaEynGDy2A/); repo: [iptv-org/iptv](https://github.com/iptv-org/iptv).
- Debloating & restyling Android TV: video by @ikevinadams (https://www.instagram.com/reel/Dey7OjuJ7pF/); repo: [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv).
