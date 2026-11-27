---
title: Nate Herk's setup for professional-looking Claude websites (Emil Kowalski, Impeccable, Taste, Figma MCP, Playwright)
summary: A 27-second reel giving a four-step setup so Claude designs, builds, tests and screenshots websites that look professionally designed.
tags: [claude-code, skills, web-design, emil-kowalski, impeccable, taste-skill, figma-mcp, playwright]
source_url: https://www.instagram.com/reel/DdJ5ynbDxqS/
author: "@nateherkai"
posted: 2026-09-11
use_when: building a website with Claude Code and wanting it to look designed rather than generic; choosing design skills for Claude; setting Claude up to test and screenshot its own UI
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
Nate Herk's short version of the same stack as the Peter Griffin AI reel: add design rule skills, add a taste skill so Claude references great sites, then connect Figma MCP and Playwright so Claude can design, build, test and screenshot. After that you describe the site in plain English.

## Key points
1. Add **Emil Kowalski's design skills** and **Impeccable**: rules for typography, spacing, layout and animation.
2. Add the **Taste skill** so Claude references great websites instead of the generic AI look.
3. Connect **Figma MCP** and **Playwright** so Claude can design, build, test and screenshot what it creates.
4. Describe the website in plain English and let it handle the rest.

## Details
- On screen: Emil Kowalski's X profile (currently at Linear, runs animations.dev, site emilkowal.ski) and sample generated sites.
- Comments: one viewer asked for "one actual example"; another said Impeccable seemed bugged and its GitHub repo needed a fix (single unverified report).

## Filled in from research
Install commands and repos for every piece are in the companion note [Three design skills plus Figma MCP and Playwright](2026-10-19-three-design-skills-plus-figma-mcp-and-playwright-for-pro-websites.md):
- Emil Kowalski: `npx skills@latest add emilkowalski/skills` ([repo](https://github.com/emilkowalski/skills)).
- Impeccable: `npx skills add pbakaus/impeccable` ([repo](https://github.com/pbakaus/impeccable)).
- Taste: [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill).
- Figma MCP: `claude mcp add --transport http figma https://mcp.figma.com/mcp` ([Figma docs](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation)).

## Review 2026-11-27
- Impeccable's README now installs with `npx impeccable install`. This also sets up a design hook that scans UI files the agent edits. `npx impeccable detect src/` scans on demand. Source: [pbakaus/impeccable](https://github.com/pbakaus/impeccable)
- Taste: the repo now holds one skill. Install it with `npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"`. Its other styles moved to `Leonxlnx/taste-skill-classics`. Source: [taste-skill README](https://github.com/Leonxlnx/taste-skill)
- Playwright MCP for Claude Code: `claude mcp add playwright npx @playwright/mcp@latest`. Source: [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)
