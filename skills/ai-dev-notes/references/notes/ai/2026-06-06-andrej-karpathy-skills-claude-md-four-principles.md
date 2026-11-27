---
title: Andrej Karpathy's four coding principles as a Claude Code skill
summary: A popular GitHub repo with no code, just a CLAUDE.md that turns Karpathy's complaints about LLM coding agents into four principles you can install as a plugin.
tags: [claude-code, karpathy, claude-md, skills, coding-agents, prompting]
source_url: https://www.instagram.com/reel/DZQtxtsT_ED/
author: "@techie007.dev"
posted: 2026-06-06
language: hi
use_when: starting a new Claude Code or Codex project and writing its CLAUDE.md; the agent keeps guessing, over-engineering or touching unrelated code; looking for a minimal behaviour-guidelines file
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
A GitHub repo with no code but over 150,000 stars (the creator's figure) captures Andrej Karpathy's observations about coding agents such as Claude Code and Codex. Someone converted his four principles into skills you can import directly. The link was in the creator's pinned comment and broadcast channel, not in the reel.

## Key points
- The problem, quoted on screen from Karpathy's post: models make wrong assumptions and run with them without checking, do not manage confusion, ask for clarification, surface inconsistencies or push back; they overcomplicate code and APIs (1000 lines where 100 would do) and do not clean up dead code; they sometimes change or remove comments and code they do not understand, even when unrelated to the task.
- The fix, shown as a table of four principles and what each addresses:
  - **Think Before Coding**: wrong assumptions, hidden confusion, missing tradeoffs
  - **Simplicity First**: overcomplication, bloated abstractions
  - **Surgical Changes**: edits outside the task, touching code you should not
  - **Goal-Driven Execution**: leverage through tests first and verifiable success criteria

## Details
**Tools & links mentioned**
- Claude Code, Codex; the repo is a single CLAUDE.md-style file (link only in pinned comment; see research).

**How to apply**
- Install the plugin or append the file to a project's CLAUDE.md (commands below), then check the agent now states assumptions and keeps diffs small.

## Filled in from research
- Repo: [github.com/forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) (the page also shows it under `multica-ai/andrej-karpathy-skills`). It contains a single CLAUDE.md.
- Install as a plugin from Claude Code: `/plugin marketplace add forrestchang/andrej-karpathy-skills` then `/plugin install andrej-karpathy-skills@karpathy-skills`.
- Or per project: `curl -o CLAUDE.md https://raw.githubusercontent.com/forrestchang/andrej-karpathy-skills/main/CLAUDE.md` (new project), or append the same file to an existing CLAUDE.md. Read the file before adding it.
- The four principles, per the README: state assumptions and surface multiple interpretations, push back when something simpler exists; write the minimum code with no speculative features; touch only what was asked, match existing style, mention unrelated dead code rather than deleting it; turn tasks into verifiable goals (for example write a failing test first) and loop until they pass.
- I did not verify the "1.5 lakh stars" figure.

## Review 2026-11-27
- The repo now lives at [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills), and `forrestchang/andrej-karpathy-skills` redirects there.
- It has about 236k stars, so it has passed the reel's 1.5 lakh figure.
- The README's install commands have not changed and still work through the redirect: `/plugin marketplace add forrestchang/andrej-karpathy-skills`, `/plugin install andrej-karpathy-skills@karpathy-skills`, and the curl of the raw CLAUDE.md.
