---
title: End long Claude Code sessions with a six-part handoff file, then /clear
summary: Because /compact can carry wrong assumptions forward, ask Claude for a handoff file (goal, status, files, changes, failed approaches marked "do not repeat", next step), then /clear and resume from it.
tags: [claude-code, context, compact, clear, handoff, long-sessions, workflow]
source_url: https://www.instagram.com/reel/DgZl_shIe3K/
author: "@buildbizwithai"
posted: 2026-12-01
use_when: a Claude Code session has run long and keeps reviving the same bug; about to /compact or /clear; handing work to a new session, another agent or tomorrow
accuracy: verified
reviewed: 2026-12-06
---

## TL;DR
The longer a Claude Code session runs, the worse it gets, and `/compact` alone does not fix it: the summary can carry the same wrong assumptions forward, so the same bug keeps coming back. Instead, have Claude write a handoff file, start clean, and resume from the file.

## Key points
1. Before ending the session, ask Claude for a handoff file with six things:
   1. the goal
   2. where things stand
   3. the files involved
   4. what changed
   5. what failed and why, marked "do not repeat"
   6. the next step
2. Check that failed approaches are actually marked as failed before you reset.
3. Run `/clear` (or open a new session) and say: "Read the handoff file, check the current files, and continue from the next step."
4. The new session starts with a plan and a record of what has already been ruled out.

## Details
**How to apply**
- Save the file in the repo (e.g. `HANDOFF.md`) so it survives `/clear` and can be read by any agent; delete or archive it when the task is done.
- "Check the current files" matters: the handoff can be wrong too, and the code is the source of truth.

## Filled in from research
- Claude Code's docs: `/clear` starts a new conversation with an empty context (the old one stays on disk and can be resumed with `/resume`); `/compact [instructions]` summarises the conversation so far and accepts focus instructions, e.g. `/compact keep the API changes and the test commands`. The best-practices page recommends `/clear` between unrelated tasks. Sources: [Commands](https://code.claude.com/docs/en/commands), [Best practices](https://code.claude.com/docs/en/best-practices).
- No public copy of the creator's exact prompt was found; the caption's six items are enough to write it.

Related: [Tier-one token habits](2026-04-07-claude-code-token-limit-tips-tier-one.md) (when to /clear), [Lead agent and helpers with a task file](2026-11-19-lead-agent-and-helpers-in-worktrees-harness-pattern.md) (the same file-based handoff idea for parallel agents).
