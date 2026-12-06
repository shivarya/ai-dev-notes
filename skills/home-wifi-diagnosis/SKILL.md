---
name: home-wifi-diagnosis
description: Diagnoses a slow or unstable home Wi-Fi network with a terminal coding agent (Claude Code, Codex) using a read-only four-stage audit (radio link, routing hops and double NAT, DNS latency, throughput and bufferbloat), then guides one-at-a-time router changes with a before/after table. Use when the user says "my Wi-Fi is slow", has lag, buffering or dropping video calls, sees low link rates, asks which router channel or channel width (80 vs 160 MHz) to use, suspects double NAT or slow DNS, or wants an agent to tune their home network. For Android TV or Google TV problems, see android-tv-setup; for Windows PC cleanup, see windows-dev-setup.
---

# Home Wi-Fi Diagnosis with a Terminal Agent

A terminal coding agent can measure what actually makes home Wi-Fi feel slow (weak radio link, crowded channel, double NAT, slow DNS, bufferbloat) without changing your ISP plan. The outcome is a ranked list of real issues, a split between safe computer-side fixes and router changes, and a before/after table once changes are made.

## When to use / when not to

**Use when:**
- Home Wi-Fi feels sluggish, link rates look low, or video calls stutter although the plan speed tests fine.
- Choosing a router channel, channel width or band, or checking for double NAT or slow DNS.

**Do not use when:**
- Expecting tuning to raise your ISP or cellular plan's raw ceiling: local tuning fixes link rate, DNS and bufferbloat, not upstream bandwidth.
- The problem is a slow or ad-filled TV home screen (see `android-tv-setup`).

## Steps

### 1. Run the read-only audit

Follow Bruno Volpato's four-stage diagnostic structure (the prompt below is our own wording of it). Diagnose first; change nothing until the user has seen the results.

**Rules before running:** keep checks read-only, avoid `sudo` unless you review the exact command, run ping/latency checks separately from speed/load tests so load latency does not pollute idle latency, and never paste Wi-Fi passwords, router admin passwords or your public IP into a chat.

On Windows the agent should use `netsh wlan show interfaces`, `netsh wlan show networks mode=bssid`, `tracert`, `Resolve-DnsName` and `Test-NetConnection` instead of macOS tools. `networkQuality` is macOS-only; use a browser bufferbloat test or a CLI speed test elsewhere.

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

### 2. Apply router changes yourself, one at a time

Router changes are system-changing, so the user makes them in the router's admin page, not the agent.

1. Screenshot or export the current router settings first (many routers offer a config backup).
2. Change one setting at a time and re-run the relevant test after each.
3. Revert if devices drop. If 160 MHz is unstable, go back to 80 MHz.
4. Do not give the agent the router password.

### 3. Re-test and compare

Ask the agent to re-run the same four stages in the same order and produce the Before vs. After table. Keep only the changes that measurably helped.

## Caveats

- **Gains are anecdotal (as of 2026-12-06):** reported wins (about 2x link rate, 28% lower idle latency, 19% faster DNS) come from single setups. Wider 160 MHz channels can be unstable in crowded apartment buildings.
- The original X thread needed a login to read verbatim, so the prompt above is written from the verified four-stage structure, not copied.

## Credits

- Agent Wi-Fi diagnosis & tuning: video by @sourcetms (https://www.instagram.com/reel/DgG1fBMjw_-/); primary thread: [Bruno Volpato on X](https://x.com/brunovolpato/status/2124706066516885709); coverage: [Tom's Guide](https://www.tomsguide.com/ai/i-asked-chatgpt-and-claude-to-speed-up-my-home-wi-fi-heres-which-one-actually-worked).
