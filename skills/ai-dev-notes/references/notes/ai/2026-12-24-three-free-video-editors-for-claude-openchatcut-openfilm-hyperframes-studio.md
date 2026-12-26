---
title: Three free video editors to pair with Claude - OpenChatCut, OpenFilm and HyperFrames Studio
summary: Instead of re-rendering for every small fix, let Claude edit inside a real timeline you can also change by hand, using OpenChatCut, OpenFilm or HyperFrames Studio.
tags: [video-editing, claude-code, openchatcut, openfilm, hyperframes, mcp, captions, motion-graphics, open-source]
source_url: https://www.instagram.com/reel/DhVf1MNOh4T/
author: "@technicallyhash"
posted: 2026-12-24
use_when: editing videos or reels with Claude Code and wanting to see and fix cuts by hand; choosing an AI video editor; adding captions or cutting pauses
accuracy: verified
reviewed: 2026-12-26
---

## TL;DR
Editing video through Claude alone means waiting for a render to see each cut. These three editors give Claude a visible timeline, so you can watch the edit and fix it yourself.

## Key points
1. **OpenChatCut:** Claude cuts pauses and adds captions that stay off your face, on a real timeline where you can drag clips.
2. **OpenFilm:** the video takes shape on screen while Claude builds it; change anything by hand or by asking.
3. **HyperFrames (HeyGen):** a studio for Claude's motion graphics. Each trim, split or move is saved to the files Claude works from.

## Details
**Tools & links mentioned:** the creator's pinned comment points to their own site for the links (not read); the official repositories are below.

## Filled in from research
Checked 2026-12-26; none of the three was installed or tested.

| Editor | Best for | Licence | Stars | Connect to Claude Code |
|---|---|---|---|---|
| [OpenChatCut](https://github.com/0xsline/OpenChatCut) | cutting talking-head footage by transcript | AGPL-3.0 | ~3,800 | run the app, then use its MCP endpoint |
| [OpenFilm](https://github.com/openfilm/openfilm) | making a film with the agent, then hand-editing | MIT | ~11,400 | plugin or skill |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | motion graphics written as HTML | Apache 2.0 | ~114,000 | plugin or skill |

**OpenChatCut** (Node.js 24; there is also a Docker setup):
```bash
git clone https://github.com/0xsline/OpenChatCut.git
cd OpenChatCut
npm install
npm run dev
```
Its MCP endpoint is `http://localhost:5199/api/external-mcp/mcp`, and the repository's `.mcp.json` already contains the connection. The one-click Pro desktop app is a separate product with a 7-day trial.

**OpenFilm** (skill needs Node 22.2+ and ffmpeg; there is a macOS/Windows app too):
```bash
npx skills add openfilm/openfilm
```
Or in Claude Code: `/plugin marketplace add openfilm/openfilm`, then `/plugin install openfilm`. It can hand the timeline to Premiere Pro, Final Cut Pro or DaVinci Resolve.

**HyperFrames:**
```bash
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes
```
The Studio has a free plan; the browser version needs a HeyGen account.

Related: [Build a free AI reel editor in the Claude desktop app](2026-11-19-ai-reel-editor-in-claude-desktop-hyperframes-ffmpeg-whisper.md) and [Editing a whole video with Claude Code](2026-10-26-editing-video-with-claude-code-remotion-ffmpeg.md).
