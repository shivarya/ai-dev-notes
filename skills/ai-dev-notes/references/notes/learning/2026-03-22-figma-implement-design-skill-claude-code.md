---
title: Turning a Figma design into code with Figma's Implement Design skill
summary: Instead of sending Claude a screenshot, connect the Figma MCP and use Figma's official "Implement Design" skill so Claude reads real typography, spacing and auto-layout data.
tags: [figma, claude-code, mcp, skills, design-to-code, frontend]
source_url: https://www.instagram.com/reel/DWL5C0LARe1/
author: "@shai.hq"
posted: 2026-03-22
use_when: building a website or app from a Figma design; sharing designs with Claude Code; setting up the Figma MCP
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
Stop pasting Figma screenshots into Claude, which the creator says produces "AI slop". Use the official Figma skill "Implement Design" with the Figma MCP to get a close 1:1 build.

## Key points
- Prerequisites: latest Claude Code and the Figma MCP installed.
- Check the skill exists: type `/skills` and look for **implement-design**.
- Prompt from the reel (caption version): "Convert this Figma design into a functioning website: [Figma link]". Spoken version: convert the design into a production website, refer to implement-design, then add the Figma link.
- The skill fetches full layer context: typography, spacing, auto-layout properties.
- Caption also claims it uses your existing design system instead of recreating one.
- The Notion step-by-step doc is DM'd to commenters of "Doc".

## Details
**Tools & links mentioned**: Claude Code, Figma MCP server, Figma's Implement Design skill.

## Filled in from research
- Official source: the skill lives in [github.com/figma/mcp-server-guide](https://github.com/figma/mcp-server-guide); Figma's docs say to install it as a plugin for Claude Code or Cursor from that repo. Source: [Figma developer docs search result](https://developers.figma.com/docs/figma-mcp-server/skill-figma-implement-design) (page did not load when fetched).
- A third-party catalog lists `npx -y skills add figma/mcp-server-guide --skill implement-design --agent claude-code`; another uses `figma-implement-design`, so check the exact name in the repo. The Figma MCP must be connected first (`claude mcp add figma` per a third-party guide; check Figma's MCP docs). The skill needs Figma URLs containing file key and node ID. Source: [catalog](https://claudemarketplaces.com/skills/figma/mcp-server-guide/implement-design)
- The reel says it is "already available in your Claude Code", which may reflect a bundled plugin; I could not confirm that.

## Review 2026-11-27
- The `figma-implement-design` skill was removed from Figma's repo in May 2026 (commit "Sync figma-plugin skills to v2.1.56"). The current skill for turning a design into code is **`figma-design-to-code`**, so look for that in `/skills` rather than implement-design. Source: [github.com/figma/mcp-server-guide/tree/main/skills](https://github.com/figma/mcp-server-guide/tree/main/skills)
- Official install for Claude Code is now the Figma plugin from Anthropic's marketplace, which bundles the MCP server settings and the skills: `claude plugin install figma@claude-plugins-official`. Manual MCP only: `claude mcp add --transport http figma https://mcp.figma.com/mcp`. Source: [mcp-server-guide README](https://github.com/figma/mcp-server-guide)
