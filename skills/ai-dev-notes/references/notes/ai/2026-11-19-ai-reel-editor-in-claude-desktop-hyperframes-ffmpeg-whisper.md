---
title: Build a free AI reel editor in the Claude desktop app (HyperFrames, FFmpeg, Whisper, yt-dlp)
summary: A four-step setup for editing Reels with Claude Code in the desktop app - one project folder, four free tools, a style sheet learned from 3-5 reference reels, then drop footage and prompt.
tags: [claude-code, video-editing, reels, hyperframes, ffmpeg, whisper, yt-dlp, claude-desktop, workflow]
source_url: https://www.instagram.com/reel/Df6VWK9hPZJ/
author: "@devatalks_ai"
posted: 2026-11-19
use_when: editing a reel or short video with Claude Code; setting up a reusable AI video-editing folder; wanting captions, cuts and motion graphics without an editing app
accuracy: verified
reviewed: 2026-11-27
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
