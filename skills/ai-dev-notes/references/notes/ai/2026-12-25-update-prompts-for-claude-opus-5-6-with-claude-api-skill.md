---
title: Update your app's prompts for Claude Opus 5.6 with one line from Anthropic's guide
summary: Anthropic's Opus 5.6 prompting guide opens with a /claude-api line that checks a project's prompts against the guide and changes only what you confirm; it is meant for apps that call the API, not for Claude Code itself.
tags: [claude, opus-5-6, prompting, claude-api-skill, claude-code, effort, migration]
source_url: https://www.instagram.com/reel/DhYGYh2OLgd/
author: "@ethan.knowsai"
posted: 2026-12-25
use_when: moving an app that calls the Claude API to Opus 5.6; an Opus 5.6 agent reads too much, checks in too often or gets cut off; choosing an effort level
accuracy: verified
reviewed: 2026-12-26
---

## TL;DR
Anthropic's prompting guide for Opus 5.6 has a ready-made line for Claude Code that reviews your project's prompts against the guide. The reel leaves out an important limit: the guide is for applications that call the API, and says you do not need to add its prompts to Claude Code.

## Key points
- Paste the line from the top of the official guide into Claude Code. It finds instructions that no longer fit and asks before changing them.
- Why bother: the same effort level gives a different amount of thinking than on 5.5, and 5.6 can read more than a task needs.

## Details
**The line** (withheld in the reel, partly visible on screen, taken here from the guide):

```text
/claude-api update my prompts for claude-opus-5-6 using https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6. Only fix behavior that I confirm.
```

## Filled in from research
From Anthropic's [Prompting Claude Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6):
- **Scope:** keep prompts that work on 5.5 and change them only where you see a behaviour the guide describes. Prompts written for older models should go through the 5.5 guide first.
- **Effort:** start at `medium`, the default, and test several levels, including `low`.
- **Agentic coding:** set `max_tokens` to 128,000 and stream; thinking counts toward the limit.
- **Reads too much:** the guide has a "keep each tool output small" text that cut cost 10-33% on document and research tasks. It is not recommended for coding.
- **Long commands:** the 1-hour prompt cache cut the cost of such tasks by about 20-25%.
- **Visual work:** adding "Make visuals look better." improved most visuals, for about 15-40% more output tokens.

Related: [Ten Claude Code habits that make newer models worse](2026-12-11-prompt-audit-ten-habits-that-make-claude-code-worse.md) covers the matching clean-up for CLAUDE.md, rules and skills.
