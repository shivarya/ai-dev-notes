---
title: Ponytail for Claude Code, re-benchmarked with Haiku 4.5 and Opus 4.8
summary: A creator reran the Ponytail "write less code, reuse what exists" skill's own benchmarks and says the gains are bigger with Opus than with Haiku, though other sources report much smaller effects.
tags: [claude-code, ponytail, skills, benchmarks, token-cost, opus]
source_url: https://www.instagram.com/reel/DZyKQedpGTA/
also_from: [https://www.instagram.com/reel/DatPOdiTLTA/]
author: "@chase.h.ai"
posted: 2026-06-21
use_when: trying to cut Claude Code cost, speed or code bloat; writing a CLAUDE.md or skill that tells the agent to reuse existing libraries; deciding whether a viral Claude Code skill is worth installing
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
Ponytail is an open source repo that tells Claude Code to reuse what already exists (library, dependency, built-in feature) instead of writing new code. Its published benchmark used Haiku 4.5; the creator reran it with Haiku 4.5 and Opus 4.8 and reports larger savings on Opus. The numbers come from a small run, so treat them as indicative.

## Key points
- Ponytail's own claim, as the creator quotes it: about 30% faster and 20% cheaper, measured with Haiku 4.5 only.
- Comparison shown on screen (lines of code reduction): their published run 54%, creator's Haiku 4.5 run 56%, creator's Opus 4.8 run 71%.
- Cost: about 25% lower with Haiku, 53% lower with Opus.
- Speed: about 30% faster with Haiku, 71% faster with Opus.
- The creator's explanation: bigger models are more verbose and like to build things from scratch, so telling them "if it already exists, use it" saves more.
- The on-screen table shows the creator's runs used N=2 per model (Ponytail's published run used N=4), so the sample is small.
- Caption only says to comment "agent" for the creator's Claude Code guides; that is unrelated to the Ponytail data.

## Details
**Tools & links mentioned**
- Ponytail (open source, no URL in the reel; see research below)
- Claude Haiku 4.5 and Claude Opus 4.8 as the test models

**How to apply**
1. Install Ponytail in Claude Code (commands under research).
2. Try it on a real repo and compare lines changed, cost and time with and without it, rather than trusting any headline number.

**Comments on the reel (strangers, unverified)**
- One heavy Max 20x user says they used to hit weekly limits within 4 days and, with Ponytail, were at 17% usage with 2 days left.
- Another says efficiency metrics miss the point: the aim is simple solutions for simple tasks, and the terse "lazy" style is a by-product.
- Another says it is just a "follow YAGNI" prompt; a commenter asks whether intelligence stays the same (no answer in the comments).

## Filled in from research
- **What it is and install:** Ponytail by Dietrich Gebert, MIT licence, works as a skill/plugin for Claude Code and other agents. Install inside Claude Code: `/plugin marketplace add DietrichGebert/ponytail` then `/plugin install ponytail@ponytail`. Source: [github.com/dietrichgebert/ponytail](https://github.com/dietrichgebert/ponytail)
- **Project's current claims:** the README now reports (Ponytail 5, 39 tasks, 5 runs each) about 53% less code, 41% less time, 26% lower cost and 45% fewer tokens versus no skill. Same source.
- **Caveats from secondary write-ups (not verified by me):** one says the project's own benchmark page revised an earlier 80 to 94% claim down to about 4% against a fairer baseline; another cites an independent JetBrains test with a median 15% code reduction over 80 paired tasks and says a seven-word "YAGNI, one-line solutions" prompt scored the same on Ponytail's benchmark. See [Better Stack guide](https://betterstack.com/community/guides/ai/ponytail-ai/), [Flavio Copes deep dive](https://flaviocopes.com/ponytail.md) and [Ponytail on a large project (pt-BR)](https://horadecodar.com.br/?p=47050). The headline figures vary a lot between sources and versions.

Note: the sensible test is the one the creator did, on your own repo, with the model you actually use.

## Update 2026-11-25 (second Ponytail reel, @techie007.dev, 2026-07-12, Hindi)
- Framing: agents write far more code than needed, often duplicating existing utilities; Ponytail makes them check for reusable code first and write only what is truly new ("He says nothing. He writes one line. It works.").
- The repo card shown then claimed about 54% less code (up to 94%), about 20% cheaper, about 27% faster, support for 20 agents, MIT licence.
- Research: the README describes a "reuse ladder" (is the code needed at all, does the codebase or stdlib already do it, only then write) and supports Claude Code, Copilot CLI, OpenCode, Gemini CLI and others ([install guide, knightli](https://knightli.com/en/2026/06/24/ponytail-ai-agent-coding-plugin-guide/)). Reviews caution that instruction-based rules cannot guarantee compliance and the star count looks inflated.
- Ponytail also appears in the list notes [four token-saving plugins](2026-11-14-four-token-saving-claude-code-plugins-ponytail-graphify-rtk-ui-ux-pro-max.md) and [ten GitHub repos for Claude](2026-11-03-ten-github-repos-to-power-up-claude.md).
