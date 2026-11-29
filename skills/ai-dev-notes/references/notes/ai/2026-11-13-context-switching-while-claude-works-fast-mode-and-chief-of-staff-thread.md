---
title: Staying focused while Claude works - fast mode, one "chief of staff" thread, and rote tasks for the wait
summary: Nick Saraev's three ways to cut the context-switching cost of waiting on Claude: pay for fast mode, talk to one main agent that spawns background threads, or fill the wait with mindless tasks.
tags: [claude-code, productivity, context-switching, fast-mode, background-agents, focus]
source_url: https://www.instagram.com/reel/DfsnucxTM5k/
author: "@nick_saraev_unfiltered"
posted: 2026-11-13
use_when: juggling several Claude Code sessions and feeling scattered; waiting on long agent runs; deciding whether fast mode is worth the cost; planning a day of agent-heavy work
accuracy: mostly-right
reviewed: 2026-11-29
---

## TL;DR
Switching between tasks while Claude works leaves "attention residue": part of your mind stays on the old task for around 20 minutes. Nick Saraev's fixes, in his order of preference: use fast mode so answers come back before you drift, treat one agent as a "chief of staff" that spawns background threads so you only ever talk to one thread, or spend the wait on rote work or exercise instead of anything learning-heavy.

## Key points
- **The cost:** he says each switch leaves about 20-30% of your mind on the previous task, taking around 20 minutes to fade.
- **Fix 1, fast mode:** he uses fast mode for everything and accepts the higher bill, because answers arrive in "a tenth of the time" and he can stay on one task.
- **Fix 2, chief of staff:** keep one persistent main agent, chat only with it, and have it spawn background threads for the work. He keeps that main thread in fast mode.
- **Fix 3, use the wait:** if you cannot do either, do not start anything that needs deep thought. Do repetitive work (his example: outreach) or something physical (a treadmill) while Claude runs.
- He admits none of this is ideal; it is about clawing back some of the lost focus.

## Details
**How to apply**
- In Claude Code, `/fast` toggles fast mode (faster output at a higher price); background agents or subagents let one main session hand off work.
- Batch the reviews: check background results at set points instead of every time one finishes.

Note: his claim that one of Claude's system prompts tells it the user is "exhausted from context switching" was not checked and is treated as unverified.

## Filled in from research
- "Attention residue" comes from Sophie Leroy's 2009 paper "Why is it so hard to do my work? The challenge of attention residue when switching between work tasks" (Organizational Behavior and Human Decision Processes, 109(2), 168-181; [record](https://ideas.repec.org/a/eee/jobhdp/v109y2009i2p168-181.html)). The exact 20-minute and 20-30% figures are the creator's, not from the paper.
- Related notes: AI brain fry: why AI work burns you out and four ways to cut it (batch reviews, fewer tools), [The lead-agent harness pattern](2026-11-19-lead-agent-and-helpers-in-worktrees-harness-pattern.md) (one lead agent, helpers in worktrees), and the Chief of Staff skill in [Five lesser-known Claude skills](2026-10-15-five-lesser-known-claude-skills.md).
