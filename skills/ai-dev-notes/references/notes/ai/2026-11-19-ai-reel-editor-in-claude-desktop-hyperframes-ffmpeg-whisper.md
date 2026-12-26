---
title: Build a free AI reel editor in the Claude desktop app (HyperFrames, FFmpeg, Whisper, yt-dlp)
summary: A four-step setup for editing Reels with Claude Code in the desktop app - one project folder, four free tools, a style sheet learned from 3-5 reference reels, then drop footage and prompt.
tags: [claude-code, antigravity, video-editing, reels, hyperframes, ffmpeg, whisper, edge-tts, yt-dlp, claude-desktop, workflow]
source_url: https://www.instagram.com/reel/Df6VWK9hPZJ/
also_from: [https://www.instagram.com/reel/Dg3OPT3BhbL/]
author: "@devatalks_ai"
posted: 2026-11-19
use_when: making reels with Google Antigravity or Claude Code; editing a reel or short video with Claude Code; setting up a reusable AI video-editing folder; wanting captions, cuts and motion graphics without an editing app
accuracy: verified
reviewed: 2026-12-24
---

## TL;DR
DevaTalks shows the whole workflow for a Claude-based Reels editor: set up a folder in the Claude desktop app's Code tab, have Claude install four free tools, teach it your style from 3-5 reels, then drop raw footage in and prompt. Claude cuts pauses, adds captions, music and motion graphics, and shows a storyboard first.

## Key points
1. **Setup:** use the Claude **desktop app** (not the browser). Make a folder "AI video editor" with three subfolders: `raw footage`, `references`, `exports`. In the app open the **Code** tab, new chat, choose **Local**, pick that folder.
2. **Tools:** HyperFrames (motion graphics), FFmpeg (cuts), Whisper (captions), yt-dlp (downloading videos to study). Paste their links and ask Claude to install them.
3. **Your style:** give Claude 3-5 reels (a creator you like or your own). It studies fonts, cuts, captions and music and writes a **style sheet** for your approval.
4. **Shoot and edit:** shoot normally, drop the clip into `raw footage`, send the edit prompt. Claude shows a storyboard first, then cuts pauses and adds captions, music and motion graphics. Give feedback like you would to a human editor.

## Details
**Tools & links mentioned:** HyperFrames, FFmpeg, Whisper, yt-dlp (links shown in the video but not in the caption). The exact prompts are "in a free guide": comment EDIT, or the link in the creator's bio.

Related saved note with a deeper version of the same idea (storyboard first, Remotion for graphics): [Editing a whole video with Claude Code](2026-10-26-editing-video-with-claude-code-remotion-ffmpeg.md).

## Filled in from research
- **HyperFrames** is HeyGen's open-source HTML-to-video framework (Apache 2.0): [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes). In Claude Code: `npx skills add heygen-com/hyperframes` (or enable it via `/plugin` marketplaces), then `/hyperframes` to author compositions and `/hyperframes-cli` for init, lint, preview, render. Manual: `npx hyperframes init my-video`, then `npx hyperframes preview`. A Claude connector also exists ([claude.com/connectors](https://claude.com/connectors/hyperframes-heygen)). Review: [DEV](https://dev.to/andrew-ooo/hyperframes-review-heygens-html-to-video-for-ai-agents-170i).
- The creator's own prompt guide was not read (it sits behind the DM or the link-in-bio page).

## Update 2026-12-15 (from @life.with.akshat_, Google Antigravity version)
A second reel ([Dg3OPT3BhbL](https://www.instagram.com/reel/Dg3OPT3BhbL/)) runs the same idea in **Google Antigravity** instead of Claude, and makes reels from a topic rather than editing footage:
1. Open Google Antigravity (free; the free plan has a weekly limit, so start with short reels).
2. Let it install four free tools, approving each command: **HyperFrames** (motion graphics), **FFmpeg** (cuts), **Whisper** (captions), **Edge TTS** (voiceover; the creator notes it is unofficial, built on Microsoft's voices).
3. Drop 3 reels you like into a folder; it breaks down their transitions, animations and sound design, writes one style sheet and saves it as a **rule**, so every reel follows it.
4. Drop a voiceover or a topic, type one prompt, check the live preview, then render. No timeline editing.
The creator says the tools work but admits not running the whole flow on the free plan. The "4 free tools, 3 prompts, 1 rule" pack is gated behind commenting "ENGINE" (not read; the only public comment is someone typing the keyword).

Related: [Three free video editors to pair with Claude](2026-12-24-three-free-video-editors-for-claude-openchatcut-openfilm-hyperframes-studio.md) adds a visible timeline (HyperFrames Studio, OpenFilm, OpenChatCut).
