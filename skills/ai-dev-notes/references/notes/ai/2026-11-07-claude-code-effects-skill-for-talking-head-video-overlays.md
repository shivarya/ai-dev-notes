---
title: '/effects Claude Code skill for talking-head video overlays'
summary: A Claude Code skill whose slash commands add motion-graphic effects (glass widgets, orbit, spotlight, to-do, timeline, match cut, Apple toggles) around a person in a video; the creator withholds the install guide, which research suggests is the open-source claude-video-effects repo.
tags: [claude-code, skills, video-editing, talking-head, effects, ffmpeg]
source_url: https://www.instagram.com/reel/DfdHrHOKwO9/
author: "@david_knowsai"
posted: 2026-11-07
use_when: editing a talking-head or short-form video; looking for Claude Code skills that add overlays or motion graphics; setting up a video workflow with Claude Code
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
Upload a video to Claude Code, then type a slash command such as `/effects glass widgets` and it adds a visual effect around the speaker. The creator gives the skill and full command list only via a "comment effects" setup guide (DM), so the install details below come from research.

## Key points
Commands shown in the reel (spoken as "slash effects ..."):
- `glass widgets`: floating glass panels around you.
- `orbit`: video thumbnails circle around your head.
- `spotlight`: darkens the background while keeping you lit.
- `to do`: a checklist beside you that ticks off as you talk.
- `timeline`: an editing timeline with a glowing playhead.
- `match cut`: fast cuts between news pages with the same word staying locked in place.
- `Apple toggles`: iPhone-style switches turning on under your face.
- Frames also show a newspaper-style page ("Morning Circuit") with a highlighted word and a "CUTS" label for the match-cut effect.

## Details
**Tools & links mentioned:** Claude Code; the `/effects` skill (not linked in the reel).

**How to apply:** The reel gives no steps beyond uploading the video and typing the command. Exact argument syntax is not specified.

## Filled in from research
- The comments file had no comments, and the creator's own guide is behind a comment-and-DM gate, so I did not obtain it.
- A public open-source skill with matching command names exists: **claude-video-effects** by Vibha-Ramprakash, 51 effects including glass-widgets, orbit, spotlight, checklist, timeline, match-cut and apple-toggles. Repo: https://github.com/Vibha-Ramprakash/claude-video-effects (listing: https://skillsllm.com/skill/claude-video-effects). MIT licence.
- Listed install: clone the repo into `~/.claude/skills/effects`, restart Claude Code; first use runs a setup script. Needs ffmpeg and Python 3.12; works best with a vertical phone video with the speaker in frame.
- Note: the listing does not mention David Ho, so it is not confirmed that this is the skill he uses; command names overlap strongly, but check the repo's README and code before installing anything.

## Review 2026-11-27
- **Author:** the repo is by Vibha Ramprakash (@vibha.in.progress), not the reel's creator, so it remains unconfirmed that it is his skill.
- **Install, per the README:** `git clone https://github.com/Vibha-Ramprakash/claude-video-effects ~/.claude/skills/effects` (on Windows PowerShell use `$HOME\.claude\skills\effects`), then restart Claude Code. The README asks for ffmpeg and Python (no version stated; it installs them if missing), not specifically Python 3.12.
- **Command names** use hyphens: `/effects glass-widgets`, `orbit`, `spotlight`, `todo`, `timeline`, `match-cut`, `apple-toggles`, with timing such as `/effects orbit from 3 to 6 seconds`.
- **Licence:** MIT for the code; fonts are SIL OFL or Apache 2.0. The 51 effects are free "starter versions" of a paid studio, which the README advertises.
- Source: [claude-video-effects README](https://github.com/Vibha-Ramprakash/claude-video-effects).
