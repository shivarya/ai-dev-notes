---
title: claude-token-counter, a local tool to see what Claude Code usage would cost
summary: A free npm tool that reads local Claude Code transcripts to show token use and list-price cost per model, used by the creator to show how expensive Fable 5 would have been.
tags: [claude-code, tokens, cost, npm, tooling, fable-5, opus]
source_url: https://www.instagram.com/reel/DZvsN_3pUis/
author: "@edhonour"
posted: 2026-06-18
use_when: checking Claude Code token usage or cost; deciding whether a more expensive model is worth it; comparing usage across models on a Max plan
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
The creator built a token analysis tool when Fable 5 was free for a limited time, to see what his usage would cost if he had to pay. He found it surprisingly high: roughly three days of Fable 5 use cost a lot more than his much longer use of Opus 4.8. You can run the tool yourself to see your own numbers; it works locally.

## Key points
- On-screen terminal dashboard ("Claude Code Token Tracker") shows current session, today, and all-time tokens and estimated cost per model, plus recent requests.
- A banner in the video reads "3 long prompts $184.75" (the amount for a few long prompts).
- The tool only tracks one server (machine) at a time; the creator works across several.
- His conclusion: Fable 5 is very good for big tasks but so token-hungry and costly that you should use it strategically.
- Install (from the caption): `npm i -g maludb/claude-token-counter` or https://github.com/maludb/claude-token-counter

## Details
**Tools & links mentioned**
- claude-token-counter: https://github.com/maludb/claude-token-counter
- Models: Fable 5, Opus 4.8

**How to apply**
- Run the tool to see per-model token use and what it would cost at API rates, especially if you are on a flat plan and want to know what a pricier model would add.

## Filled in from research
From the repo README (https://github.com/maludb/claude-token-counter):
- Run without installing: `npx claude-token-counter`; global install provides `claude-token-counter` and `claude-tokens`. Requires Node.js 20+ and Claude Code used at least once.
- It reads local session transcripts in `~/.claude/projects/` and sends nothing over the network; costs shown are list-price equivalents, not a bill.
- You can mark a task with `claude-token-counter mark start "label"` and `mark end`.
- Prices are hard-coded in a `PRICES` table (Opus, Sonnet, Haiku, Fable); other models show $0 until added.
- Note: the video mentions rumours that Fable 5 is coming back; that is the creator's hearsay, not verified here.

## Review 2026-11-27
- The `PRICES` table matches models by family name only (per million tokens): fable $10/$50, opus $5/$25, sonnet $3/$15, haiku $1/$5. Newer models get the old family rate, so the tool overstates the cost of:
  - Fable 5.2 ($8/$40)
  - Opus 5.5 ($4/$20)
  - Sonnet 5 and 5.5 ($2/$10)
  - Haiku 5.5 ($0.10/$0.50)
- Only unknown families show $0. Sources: [token-counter.js](https://github.com/maludb/claude-token-counter/blob/main/token-counter.js), [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- The repo is tiny (6 stars), with no commits since 15 June 2026. The README gives three ways to run it: `npx claude-token-counter`, `npm install -g claude-token-counter`, or `npx github:maludb/claude-token-counter`.
