---
title: AI slop vs senior designer, the UI before-and-after trend (unslop skill)
summary: A short explainer on the trend of turning AI-generated "slop" interfaces into polished UI, started by Damir Sokolovsky's video on X, who said he would release a skill packaging his design principles.
tags: [ui-design, ai-design, claude-code, skills, unslop]
source_url: https://www.instagram.com/reel/DfGCFq_KBl7/
author: "@griffinwooldridge1"
posted: 2026-10-29
use_when: using Claude Code or other AI to build a UI, dashboard or app screen; wanting better design output from AI; looking for design skills for Claude Code
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
Designers are posting before-and-afters of AI-generated "slop" interfaces redone to look like a senior designer made them. The trend started with Damir Sokolovsky's video on X (over 1 million views) walking through the exact steps for a dashboard, and he said he would release a skill packaging his principles. The reel itself gives no steps.

## Key points
- Trend: before/after of AI slop turned into modern UI, covering dashboards, mobile apps and web designs.
- Origin: Damir Sokolovsky's X video showing the exact steps for fixing a slop dashboard.
- Aim: getting better design output from AI tools like Claude Code.
- The creator posts regularly about better AI design output.

## Details
**Tools & links mentioned:** Claude Code; Damir Sokolovsky's forthcoming skill (the reel only calls it "a skill that packages his design principles").

**How to apply:** the reel gives no method; see the research section.

## Filled in from research
- The skill appears to be **unslop** by Damir Sokolovsky (@heydamir): https://github.com/heydamir/unslop (README: https://raw.githubusercontent.com/heydamir/unslop/main/README.md). Works with Claude Code, Codex and Antigravity. CC BY 4.0 (credit him and link back).
- Install in Claude Code (per README): `claude plugin install unslop --marketplace heydamir/unslop`, then restart or `/reload-plugins`. Invoke with `/unslop`.
- What it does: audits for AI tells (gradients, glows, emoji labels, uneven spacing), proposes a design direction before editing, then fixes in passes (spacing, colour, icons, copy, type, layout, details, visuals, motion). Can optionally generate visuals via paid image services (asks before each) and make a short "story video". Optional Playwright/Chromium and ffmpeg.
- Note: that this repo is the skill the reel refers to is an inference from the name and author, not stated in the reel.
