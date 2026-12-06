---
title: Matt Pocock's prompt to delete code comments for AI agents, and the catch
summary: Sort every comment into Tautology, Excuse, Stale or Decision Record, delete the first three, file issues for the excuses, move decisions into ADRs and ban comments with a lint rule; but keep a one-line pointer where a workaround lives, because agents broke workarounds far more often without them.
tags: [code-comments, ai-agents, claude-code, prompt, adr, lint, refactoring, matt-pocock]
source_url: https://www.instagram.com/reel/DgXzxZ7o5P0/
author: "@cristiancruz"
posted: 2026-12-01
use_when: an agent keeps copying hacky code; cleaning up comments in a codebase that agents work on; deciding where design decisions should live (ADRs vs comments); writing lint rules for an AI-maintained repo
accuracy: mostly-right
reviewed: 2026-12-06
---

## TL;DR
Matt Pocock posted a prompt (around 20 Nov 2026) that has an agent sort every code comment into four piles and remove most of them. The reel's creator likes the "excuse" pile in particular, but points to a reply: one engineer found that without inline comments the agent broke a workaround far more often. His compromise: delete the noise, move decisions to ADRs, and leave a one-line pointer in the code.

## Key points
- **The four piles:**
  - **Tautology:** repeats what the code already says.
  - **Excuse:** a comment like "simplified for now" that lets a hack stand. The next agent reads it as permission and copies the hack everywhere.
  - **Stale:** describes code that has changed.
  - **Decision Record:** explains a real, non-obvious decision.
- **Pocock's actions:**
  - delete tautologies and stale comments
  - delete excuses and file an issue to fix each hack
  - move decisions into Architectural Decision Records (ADRs)
  - add a lint rule that bans comments
  - work in a "ratchet": not every comment has to go in one pull request
- **The catch (one engineer's report, not a study):** on a codebase of about 335k lines, with its workaround comments stripped, the agent broke a workaround in 13 of 25 runs, against 2 of 25 with the comments kept.
- **Creator's take:**
  1. Cut repeats, stale notes and excuses, and file an issue for each hack.
  2. Move big decisions into ADRs.
  3. Leave a one-line pointer in the code (e.g. "see ADR-012") so the next agent finds the reason.

## Details
**How to apply**
- Use the prompt below on one folder first, not the whole repo.
- Where a comment protects a workaround, replace it with a one-line pointer to the ADR or issue instead of deleting it.
- If you add a "no comments" lint rule, allow the pointer format as an exception.

## Filled in from research
Pocock's prompt, as reposted by [AI Engineer Guide (20 Nov 2026)](https://aiengineerguide.com/til/matt-pococks-prompt-for-removing-junk-comments/), original on [X](https://x.com/mattpocockuk/status/2123798388227403983). Paraphrased structure:
- Look at every code comment in "my codebase" (or "this section of the code") and put each in one of four categories:
  - Tautology: delete it.
  - Excuse: delete it and file an issue to fix the hacky implementation.
  - Stale: delete it.
  - Decision Record: move it into an ADR.
- Then:
  - create a lint rule banning comments in the same scope
  - take a ratchet approach, assuming not all comments will be removed in this PR
  - create a `/delete-comment` skill in the repo so the process can be repeated
  - estimate how many lines will be removed
- The 13/25 vs 2/25 reply was not on that page and could not be traced to its source; treat it as an anecdote.
