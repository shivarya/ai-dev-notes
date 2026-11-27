---
title: Three design skills plus Figma MCP and Playwright for pro-looking Claude websites
summary: A skit-style reel recommending Emil Kowalski's design skills, Impeccable and the Taste skill, then Figma MCP (design to code) and Playwright (browser testing) so Claude designs, builds and checks a site.
tags: [claude-code, skills, web-design, frontend, emil-kowalski, impeccable, taste-skill, figma-mcp, playwright]
source_url: https://www.instagram.com/reel/DerxrOmTkCt/
author: "@petergriffin.ai"
posted: 2026-10-19
use_when: building a website or landing page with Claude Code; Claude's UI looks generic or dated; turning Figma designs into code; wanting Claude to test its own site in a browser
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
A cartoon-voice skit: one character's Claude-built site looks like 2009, the other explains three skills and two tools that make Claude's websites look professionally designed. The same stack appears in a Nate Herk reel saved separately (see below).

## Key points
- **Emil Kowalski's design skills:** Kowalski is a designer and engineer who worked at Vercel and Linear (per the reel); the skills teach Claude the small details that make a site feel polished, such as smooth animations and interactions.
- **Impeccable:** gives Claude a design vocabulary for layout, typography, colour and polish, and flags the usual "AI design tells".
- **Taste skill:** built from a study of 247 real websites (creator's figure); picks an art direction instead of a generic page, uses real photos from open archives, and checks the result in a real browser.
- **Figma MCP:** lets Claude read your Figma designs and turn them into code.
- **Playwright:** lets Claude open the site in a real browser and test it.
- Claim: describe the site you want and Claude builds it "in under an hour".

## Details
**Tools & links mentioned:** none given in the reel; the setup is offered via "DESIGN" comment and the creator's broadcast channel / Telegram.

**How to apply**
1. Install the three skills (commands below).
2. Connect Figma MCP if you design in Figma; add Playwright for testing.
3. Describe the site; let Claude design, build, then screenshot/test in the browser and fix.

## Filled in from research
- **Emil Kowalski's skills:** repo [emilkowalski/skills](https://github.com/emilkowalski/skills); install `npx skills@latest add emilkowalski/skills` (README). The lead skill is `emil-design-eng`; standalone: `npx -y skills add emilkowalski/skill --skill emil-design-eng --agent claude-code`. The collection also includes animation review and an `animation-vocabulary` skill. His site: [emilkowal.ski/skill](https://emilkowal.ski/skill). His X profile (shown in the related Nate Herk reel) says he is currently at Linear and runs animations.dev.
- **Impeccable and Taste skill:** repos and install commands are in the earlier note [Five Claude Code skills for better front-end design](2026-08-04-five-claude-code-plugins-for-better-frontend-design.md): `npx skills add pbakaus/impeccable`; `npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"`.
- **Figma MCP (official):** `claude plugin install figma@claude-plugins-official`, or manually `claude mcp add --transport http figma https://mcp.figma.com/mcp` (add `--scope user` for all projects), then `/mcp` → figma → Authenticate. Source: [Figma developer docs](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation).
- **Playwright:** Microsoft's Playwright MCP server (`@playwright/mcp`) is the usual route; the exact `claude mcp add` command was not verified in this run.
- Related saved reel with the same stack: [Nate Herk's version](2026-09-11-claude-website-design-setup-emil-kowalski-impeccable-taste-figma-playwright.md).

## Review 2026-11-27
- Impeccable's README now installs with `npx impeccable install`. This also sets up a design hook that checks UI files the agent edits. `npx impeccable detect src/` scans on demand. Source: [pbakaus/impeccable](https://github.com/pbakaus/impeccable)
- The Playwright MCP command (a gap above) from Microsoft's README is `claude mcp add playwright npx @playwright/mcp@latest`. Source: [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)
- Emil Kowalski's repo is `emilkowalski/skills` (plural). The singular `emilkowalski/skill` in the standalone command above only works because GitHub redirects it, so prefer `skills`. The repo also now lists skills such as `animate`, `review-animations`, `improve-animations` and `animation-performance`. Source: [emilkowalski/skills](https://github.com/emilkowalski/skills)
