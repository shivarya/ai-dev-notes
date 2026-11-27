---
title: Five front-end design skills for Claude Code (Impeccable, Taste, Unslop, Design Extract, Playwright)
summary: Chase AI's ranking of five skills for Claude Code front-end work - two anti-slop skills, one that redesigns generic UI, one that copies a site's design tokens, and Playwright for testing.
tags: [claude-code, skills, frontend, web-design, impeccable, taste-skill, unslop, design-extract, playwright]
source_url: https://www.instagram.com/reel/DfVVhQ6gGC-/
author: "@chase.h.ai"
posted: 2026-11-05
use_when: building or restyling a UI with Claude Code; Claude's design output looks generic; wanting to reuse an existing site's colours, fonts and spacing; testing forms and edge cases in a browser
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
Chase AI's top five front-end design skills for Claude Code. It updates his earlier list (Taste, Impeccable, Playwright CLI, Awesome Design, Image to 3JS) by adding Unslop and Design Extract.

## Key points
1. **Impeccable:** identifies and removes "AI slop", and includes an in-app browser to see changes live.
2. **Taste Skill:** same goal as Impeccable but with a more creative bent; try it if you like Impeccable's idea but not its execution.
3. **Unslop:** turns boring generic AI designs into something fresh that looks made by someone who knows what they're doing.
4. **Design Extract:** point Claude Code at any existing website and reuse its colours, fonts and spacing as a template you then make your own.
5. **Playwright:** not a design skill, but for testing: e.g. a form built with Claude, Playwright spins up many invisible Chrome instances to test the edge cases, faster than manual browser control.

## Details
- Gated: "comment AGENT" for his Claude Code guides, "comment ANIMATE" for how he edits videos with Claude Code.
- Only comment: a viewer arguing it's satisfying to develop your own design taste.

## Filled in from research
- **Impeccable** ([pbakaus/impeccable](https://github.com/pbakaus/impeccable)) and **Taste Skill** ([Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)): install commands in the earlier note [Five Claude Code skills for better front-end design](2026-08-04-five-claude-code-plugins-for-better-frontend-design.md).
- **Unslop:** [heydamir/unslop](https://github.com/heydamir/unslop), works with Claude Code, Codex and Antigravity (CC BY 4.0); see [Unslop note](2026-10-29-ai-slop-to-senior-designer-ui-trend-and-unslop-skill.md).
- **Design Extract:** no single canonical skill. Candidates found: `sarveshsea/design-skills` "design-extract" (fetches HTML/CSS and has Claude synthesise colours, fonts, spacing, radii, shadows; [skills.sh](https://www.skills.sh/sarveshsea/design-skills/design-extract)); `manavarya09/design-extract` / designlang (Playwright-based, Node 20+, `npx skills add Manavarya09/design-extract`); and [arvindrk/extract-design-system](https://github.com/arvindrk/extract-design-system) (writes JSON and CSS custom properties). Review the source before installing.
- Alternatives already saved: Hallmark's `study` verb and getdesign.md / awesome-design-md give similar "reuse a site's design system" results.

## Review 2026-11-27
- **Design Extract candidate renamed:** `sarveshsea/design-skills` now redirects to [memi-design/design-skills](https://github.com/memi-design/design-skills) (very few stars). [Manavarya09/design-extract](https://github.com/Manavarya09/design-extract) is the most active candidate (about 5K stars, updated Nov 2026).
- **Impeccable:** install is now `npx impeccable install`; live mode (`/impeccable live`) is confirmed and edits a local checkout only. Source: [pbakaus/impeccable README](https://github.com/pbakaus/impeccable).
