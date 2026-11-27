---
title: Nate Herk's tier-one Claude Code token hacks for avoiding usage limits
summary: Seven easy habits from a longer YouTube video (items 1 to 7 of nine tier-one hacks) for spending fewer tokens in Claude Code, such as clearing between tasks, trimming MCP servers, plan mode and a status line.
tags: [claude-code, tokens, usage-limits, context, mcp, plan-mode, statusline]
source_url: https://www.instagram.com/reel/DW1gLxPCGUW/
author: "@nateherkai"
posted: 2026-04-07
use_when: hitting Claude Code usage limits; Claude Code sessions feel expensive or slow; setting up Claude Code habits or a status line
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
An excerpt from Nate Herk's full video on managing Claude Code tokens. The first tier is nine easy hacks; this clip covers the first seven. Core idea: keep context small, avoid wasted attempts and watch your usage.

## Key points
1. **Start fresh conversations:** use `/clear` between unrelated tasks.
2. **Disconnect MCP servers:** each connected server loads all its tool definitions into context on every message; one server alone can be about 18,000 tokens per message.
3. **Batch prompts into one message:** three separate messages cost about three times one combined message, so send "summarize, extract the issues, suggest a fix" as one prompt.
4. **Use plan mode before any real task:** lets Claude map the approach and ask questions; prevents the biggest token waste, going down the wrong path.
5. **Run `/context` and `/cost`:** `/context` shows what is eating tokens now (a breakdown by category against the cap); `/cost` shows token use and estimated spend for the session.
6. **Set up a status line:** shows the model, a progress bar of usage and tokens used (example on screen: 52,000 of 1,000,000).
7. **Keep your usage dashboard open:** check every 20 to 40 minutes so a limit does not hit out of nowhere. You could automate a text or Slack alert every 30 minutes.

## Details
**Tools & links mentioned**
- Claude Code commands `/clear`, `/context`, `/cost`, plan mode, MCP servers, status line
- Full video on YouTube (title in research below)

**How to apply**
- Do 1, 2, 4 and 5 today; add a status line (see the status-bar note from @brand.nat in this knowledge base) for constant visibility.

## Filled in from research
- The full video appears to be "18 Claude Code Token Hacks in 18 Minutes" by Nate Herk, organised in tier 1 (easy), tier 2 and tier 3 (advanced). I could not retrieve the list for tiers 2 and 3 or hacks 8 and 9 of tier 1. Sources: [AI Automation Society post](https://www.skool.com/ai-automation-society/new-video-hitting-claude-code-limits-here-are-18-easy-fixes?p=63463f03), [Geeky Gadgets summary](https://www.geeky-gadgets.com/claude-code-context-management-2/).

## Review 2026-11-27
- Tip 5: `/cost` is now `/usage`. Its Session block shows the session's tokens and estimated cost. On a subscription plan it also shows plan usage bars and a breakdown of what used your limits, with suggested fixes. `/context` still shows what is filling the context. Source: [Claude Code docs, Manage costs](https://code.claude.com/docs/en/costs).
- Tip 2 is out of date: MCP tool definitions are now deferred by default (MCP tool search). Until Claude uses a tool, only tool names and server instructions go into context, so the "about 18,000 tokens per server per message" figure no longer applies. Disabling unused servers in `/mcp` and preferring CLIs such as `gh` still saves tokens. Source: [Claude Code docs, Reduce MCP server overhead](https://code.claude.com/docs/en/costs#reduce-mcp-server-overhead).
