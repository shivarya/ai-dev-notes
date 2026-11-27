---
title: Editing a whole video with Claude Code, Remotion, Whisper and FFmpeg
summary: A workflow where Claude Code edits a talking-head video end to end, starting from a storyboard table and using Whisper for word timing, Remotion for motion graphics and FFmpeg for colour.
tags: [claude-code, video-editing, remotion, whisper, ffmpeg, yt-dlp, workflow]
source_url: https://www.instagram.com/reel/De8SPjEAuV0/
author: "@chandlerintelligence"
posted: 2026-10-26
use_when: editing a talking-head video or reel; adding captions, text-behind-subject or motion graphics with code; planning a video with Claude Code
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
The creator says Claude edited the entire reel with no manual editing app. The key habit is a storyboard first: before touching footage, Claude writes the whole video as a table, the creator corrects it, and only then does Claude build the edit. Each effect maps to a specific free tool.

## Key points
- **Storyboard before anything else (called "critical"):** a table with every spoken line, what is on screen, and which tool produces it. You agree on the plan first, then Claude builds from it.
- **Captions:** Whisper gets the timing of every word; Remotion puts them on screen. Tip: plain text with a shadow looks cleaner than a green highlight box.
- **Text behind your head:** have Claude cut you out with a person-segmentation model, then place the words behind you using Remotion.
- **Motion graphics from prompts (Remotion):** prompt bar, magazine-cover titles, tool labels and GitHub repo cards timed to speech, a 3x3 wall of reels, and vector graphics drawn by Claude.
- **Colour with FFmpeg:**
  - warm look, revealed with a slider effect (the slider itself is Remotion)
  - moody grade: curves to pull highlights down and lift the blacks, saturation down 15%, soft vignette
- **Transitions:** creator skipped the recursive zoom ("a bit too much") and used a whip pan instead.
- **Sourcing clips:** yt-dlp to download reels for the 3x3 wall.
- **Editor mockup:** a real screenshot of a timeline looks better than a generated mockup.

## Details
**Tools & links mentioned**
- Claude Code (orchestrates everything)
- Whisper (word-level timestamps)
- Remotion (captions, motion graphics, slider reveal)
- FFmpeg (colour grading: curves, saturation, vignette)
- A person-segmentation model (not named) for the cutout
- yt-dlp (downloads video from Instagram, TikTok, YouTube)

**How to apply**
1. Record the talking-head footage.
2. Ask Claude Code for a storyboard table: line, on-screen visual, tool.
3. Fix the storyboard until you agree.
4. Let Claude build: Whisper timing → Remotion captions and graphics → FFmpeg grade → render.

Note: the exact prompts and styling are not in the reel; the creator sends them to people who comment "EDIT". Only download other people's clips with yt-dlp where you have the right to reuse them.

## Filled in from research
The creator's own prompt pack was not found publicly (comments on the reel contain no link; one commenter says the paid original is by a commenter). The pieces of the workflow are documented elsewhere, enough to rebuild it:

- **Text behind your head, the official way:** Remotion has a built-in matting feature. Package `@remotion/video-matting`, function `separateVideoLayers()`, or "Remove background" in Remotion Studio. Needs Remotion 4.0.523+ and WebGPU. The effect is three stacked layers: original video, then the text, then the matted foreground (`foreground.webm`, muted) on top. Blurring the background can leave a halo around the subject. Source: [Remotion video matting guide](https://www.remotion.dev/docs/video-matting-guide)
- **A full worked example with code:** a developer edited a video entirely with a coding agent using a `storyboard.json`, a word-level `transcript.json`, SAM3 (text prompt "person" gives a mask), MatAnyone (tracks the matte through the whole clip), and Remotion for compositing. The agent renders selected frames to check its own work. Matting took the most effort (about 8 to 9 hours); the heavy models ran on Modal because a laptop could not. Sources: [write-up](https://www.adithyan.io/blog/codex-text-effects-toolchain), [repo (raw dump, will not run as-is)](https://github.com/wisdom-in-a-nutshell/adithyan-ai-videos), [SAM3](https://github.com/facebookresearch/sam3), [MatAnyone](https://pq-yang.github.io/projects/MatAnyone/)
- **Ready-made Claude Code video skills** (found in search results, not tested here): `hassancs91/claude-youtube-editor` (eight skills from raw talking-head recording to upload, [guide](https://learnwithhasan.com/guide/claude-code-video-editing/)), `digitalsamba/claude-code-video-toolkit` (Remotion, FFmpeg, ElevenLabs), and a [Kapwing skill](https://www.kapwing.com/resources/how-to-edit-videos-with-claude-code-free-ai-video-editing-skill/) that picks cut points from Whisper transcripts.
