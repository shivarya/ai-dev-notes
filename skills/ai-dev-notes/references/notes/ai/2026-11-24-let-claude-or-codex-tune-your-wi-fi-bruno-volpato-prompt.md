---
title: Let a coding agent diagnose and tune your Wi-Fi (Bruno Volpato's prompt)
summary: Running a published Wi-Fi diagnosis prompt in a terminal agent doubled a Mac's link rate, widened the channel to 160 MHz and cut idle latency 28%, without changing the internet plan's own speed.
tags: [wi-fi, networking, claude-code, codex, prompt, router, latency, dns]
source_url: https://www.instagram.com/reel/DgG1fBMjw_-/
author: "@sourcetms"
posted: 2026-11-24
use_when: home Wi-Fi feels slow or laggy; video calls drop; setting up a new router; looking for a practical everyday task to give Claude Code or Codex
accuracy: mostly-right
reviewed: 2026-12-06
---

## TL;DR
Thomas (@sourcetms) ran a prompt by Bruno Volpato that has an AI agent inspect your Wi-Fi from the terminal and optimise it. On his old 5G home box, the agent changed settings while he waited. The prompt itself is gated behind "comment link"; the original thread is public on X.

## Key points
Results shown in the reel (one person's setup):
- Mac Wi-Fi link rate doubled.
- Channel width went from 80 MHz to 160 MHz.
- 2.4 GHz devices moved to the least crowded channel.
- Idle latency 28% lower; DNS lookups 19% faster.
- Download and upload speeds did not change, because the 5G connection itself sets those limits.

## Details
**Tools & links mentioned**
- Bruno Volpato's post on X: "point Neon / Claude / Codex" at your Wi-Fi, with the full prompt in the thread: <https://x.com/brunovolpato/status/2124706066516885709>
- Any terminal agent (Claude Code, Codex)

**How to apply**
- Run a speed test and note latency before starting, so you can judge the result.
- Expect gains in link rate, latency and DNS, not in the speed you pay for: the agent can only fix the local network (channel, width, band, DNS), not the line.
- Some changes (channel width, band steering) are made in the router's admin page; decide beforehand whether you will let the agent use the router login.

**Caveats**
- Wider channels (160 MHz) can be less stable in crowded buildings; if devices start dropping, go back to 80 MHz.
- Never paste the Wi-Fi password, router admin password or your public IP into a chat.

## Filled in from research
- The original post is by Bruno Volpato (a Datadog engineer, per reposts), around 22-23 Nov 2026: "point Neon / Claude / Codex" at your Wi-Fi, with the full prompt in the thread. The X thread and an unrolled copy refused automated reading, so the prompt text is not reproduced here. Source: [X post](https://x.com/brunovolpato/status/2124706066516885709).
- Others reposted results from similar prompts: God of Prompt reported a faster DNS, cleaner channels and a separate 5 GHz network ([X](https://x.com/godofprompt/status/2124971290478182500)); another user reported 216 to 670 Mbps after the fixes ([X](https://x.com/0x0SojalSec/status/2125015095696871508)). These are single anecdotes.
- Tom's Guide tested the idea with ChatGPT and Claude: [article](https://www.tomsguide.com/ai/i-asked-chatgpt-and-claude-to-speed-up-my-home-wi-fi-heres-which-one-actually-worked) (verdict not retrieved).

## Review 2026-12-06
- The prompt's structure is public on the author's X thread: read-only, no sudo; four checks in order (RF and access-point scan, ping/traceroute, DNS compared with 1.1.1.1 and 8.8.8.8, `networkQuality -v` on macOS) and a before/after table. The speed gains are one person's result. Sources: https://x.com/brunovolpato/status/2124706066516885709, https://www.tomsguide.com/ai/i-asked-chatgpt-and-claude-to-speed-up-my-home-wi-fi-heres-which-one-actually-worked
