---
title: The lead-agent harness pattern - one lead, helpers in git worktrees, one shared task file
summary: A short reel on Anthropic's "Thousand-Agent Harness" (11 days of work in under 29 hours) and how the same shape shrinks to Claude Code - a lead agent hands out work to helpers in their own git worktrees, synced by one task-and-status file.
tags: [claude-code, agents, harness-engineering, multi-agent, git-worktrees, parallel-agents, anthropic, fable]
source_url: https://www.instagram.com/reel/Df651WlBQ20/
author: "@morenicksaraev"
posted: 2026-11-19
use_when: a big coding task could be split into parallel pieces; setting up several Claude Code agents to run overnight; designing a multi-agent harness or task board for agents
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
Nick Saraev says Anthropic's harness paper shows 11 days of work finished in under 29 hours, and that the same setup works in Claude Code: one lead agent distributes the work, a few helper agents each take a piece in their own git worktree, and one file listing every task and its status keeps them in sync. Big tasks then run in parallel, so you can start one at night and let it run.

## Key points
- On screen: a paper titled **"The Thousand-Agent Harness"**, subtitle roughly "How Fable 5.2 did 11 days of work in 28.7 hours: one lead, 999 helpers and five tables instead of a chat".
- The scaled-down recipe for Claude Code:
  1. One **lead agent** that splits the job and hands out pieces.
  2. A few **helper agents**, each working in its **own git worktree** (no stepping on each other's files).
  3. **One shared file** with every task and its status as the single source of truth.
- Result: parallel instead of sequential work; suitable for unattended overnight runs.

## Details
**How to apply in Claude Code (my reading of the reel)**
- Write `TASKS.md` (or a small table) with task, owner, status, branch.
- Start the lead session to break the job down and fill the file; start helper sessions with worktrees (Claude Code supports worktree isolation natively), each claiming one task and updating status.
- The lead merges finished branches and re-plans.

Note: the reel gives no prompts or files; this is the shape only.

## Filled in from research
- **What "11 days" refers to:** Anthropic published a computer-checked Lean formalisation of Fermat's Last Theorem on 4 Sep 2026 that took 11 days, with Claude agents working in parallel and coordinated through a shared graph of theorem statements ("Prove2Me"); earlier attempts failed because agents lost track of project state. Sources: [Anthropic research post](https://www.anthropic.com/news/formalizing-fermats-last-theorem), [The Next Web](https://thenextweb.com/news/anthropic-claude-fermat-last-theorem-lean-buzzard), [TechRadar](https://techradar.com/pro/anthropic-formalizes-fermats-last-theorem-like-never-before-using-claude-but-it-still-took-11-days-to-write-out).
- **The 28.7 hours / 1,000 agents:** third-party write-ups say Fable 5.2 redid it in 28.7 hours with one lead plus 999 helpers, citing an Anthropic engineering post of 9 Nov 2026 ([apiyi](https://help.apiyi.com/en/?p=37040), [Hermes](https://hermes-ai.net/news/anthropic-s-claude-fable-5-2-builds-a-working-os-from-an-empty-folder/)). The primary Anthropic page was not found in search, so treat the numbers as unverified.
- **Lesson that carries over:** the shared state (task graph / tables) is what makes many agents work; without it they drift. Related Anthropic guidance: [Effective harnesses for long-running agents](https://anthropic.com/engineering/effective-harnesses-for-long-running-agents). Claude Managed Agents reportedly added "dynamic workflows" of up to 1,000 agents where a lead agent plans phases (third-party: [FourWeekMBA](https://fourweekmba.com/ai-claude-managed-agents-adds-workflows-of-up-to-1000-agents/)).
- Related saved notes: [three reads for harness engineering](2026-05-22-three-reads-for-harness-engineering.md), [one agent plus playbooks](2026-09-16-one-agent-plus-playbooks-instead-of-many-agents.md).

## Review 2026-11-27
- **Primary source found:** Anthropic's Fable 5.2 launch page says a team of 1,000 Fable 5.2 agents fully formalised Fermat's Last Theorem in about 30 hours with minimal human help, against 11 days for the earlier effort. Opus 5.5 with the same setup finished 26% in 18 hours. Source: [Introducing Claude Fable 5.2 and Claude Mythos 5.2](https://anthropic.com/claude-fable-and-mythos-5-2). The exact 28.7-hour figure and the "five tables" design come only from secondary coverage.
- **Link fix:** the Fermat write-up is at [anthropic.com/research/formalizing-fermats-last-theorem](https://www.anthropic.com/research/formalizing-fermats-last-theorem). It describes dozens of agents, not 1,000.
