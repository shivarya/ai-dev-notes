---
title: Playing GTA 6 on PS5 at "60 FPS" by passing it through a PC with frame generation
summary: A Hindi reel about running GTA 6's 30 FPS PS5 output through a capture card into a PC app that adds frame generation for smooth 60 FPS, and the open question of input latency.
tags: [gta-6, ps5, frame-generation, capture-card, dlss, nvidia, latency, pc-gaming]
source_url: https://www.instagram.com/reel/Df6vKnxu7iL/
author: "@nxstory"
posted: 2026-11-19
language: hi
use_when: playing GTA 6 or another 30 FPS console game and wanting it smoother; considering a capture card plus PC frame generation; wondering about frame-generation input lag
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
The creator (who has no PS5) shows someone else's YouTube video of GTA 6 on PS5 running at 60 FPS by sending the console's video into a PC that adds frame generation. He calls it DLSS 5 and names the app as something like "Push FPS", a free developer app. His real question is input latency, which recordings can't show.

## Key points
- Setup as described: a **PS5** plus a **PC with a capture card**; the free app on the PC generates in-between frames. He thinks it may work without a capture card but the video didn't show that.
- On screen: 3840×2160 output, an overlay with "Frame rate and pacing 60.0" and GPU stage timings (input, SR, optical flow, FG, HDR, present); side-by-side "DLSS 5 ON vs OFF" comparison.
- **Latency is the open question:** frame generation and motion smoothing look great in a recording, but responsiveness while playing is unknown.
- Comments: one viewer says the video shows about 25 ms average and 59 ms 1%-low latency; another cites a reviewer saying latency rises, acceptable for single-player but not multiplayer; another says it's not DLSS 5 at all but a graphics mod plus performance mode.

## Details
Caption framing: don't sell your PS5 because GTA 6 is capped at 30 FPS; a gaming PC can get it to 60 FPS. No app link or channel name is given in the caption.

## Filled in from research
- No app called "Push FPS" was found. The documented tools that do exactly this:
  - **Veyra:** free Windows 11 app; PS5 → capture card (e.g. Elgato HD60 X) → PC → display. Its Nvidia frame-generation mode needs an **RTX 40 or 50** GPU. Its own guide says frame generation fixes smoothness, not responsiveness. Sources: [TweakTown](https://www.tweaktown.com/news/114702/free-veyra-app-uses-rtx-40-and-50-gpus-to-make-gta-6-on-ps5-look-like-60-fps/index.html), [TweakTown latency test](https://www.tweaktown.com/news/114747/gta-6-frame-generation-tool-turns-30fps-into-60fps-tested-on-spider-man-2-input-lag-is-barely-noticeable/index.html).
  - **SmoovPlay:** no capture card; streams the PS5 to the PC via the Chiaki-ng Remote Play client and uses RIFE AI frame generation, up to 120 FPS. Reported cost about 20 ms extra delay at 60 FPS, more at 90. Source: [Notebookcheck](https://www.notebookcheck.net/New-PC-app-boosts-GTA-6-PS5-performance-from-30-fps-to-60-fps-but-at-a-cost.1452776.0.html).
- Lossless Scaling (paid, on Steam) is the other common route people use for this ([Steam discussion](https://steamcommunity.com/app/993090/discussions/0/4521134679766183996)).
