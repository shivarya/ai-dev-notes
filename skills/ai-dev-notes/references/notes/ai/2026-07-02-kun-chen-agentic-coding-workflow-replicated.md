---
title: Replicating an ex-Meta L8 engineer's multi-agent coding workflow (Kun Chen)
summary: The creator watched a 45-minute video by ex-Meta L8 engineer Kun Chen on his open-source agentic coding setup and used Claude plus a one-shot install script (Mac only) to copy it; the research identifies Kun's tools.
tags: [agentic-coding, multi-agent, claude-code, workflow, wezterm, tmux, open-source, kun-chen]
source_url: https://www.instagram.com/reel/DaRvSsoNs6D/
author: "@aiwithsupreet"
posted: 2026-07-02
language: hi
use_when: setting up a multi-agent or parallel agentic coding workflow; running long overnight coding tasks; looking for terminal setups (WezTerm, tmux) for Claude Code or OpenCode
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
The creator, a developer, found a 45-minute YouTube video by Kun Chen, an ex-Meta level-8 engineer, showing his multi-agent workflow and open-source tools. He fed the video's transcript and links to Claude, which is replicating the setup, and wrote a script that installs all the tools at once. Only Mac scripts exist.

## Key points
- Source video: about 45 minutes, covering how Kun's multi-agent workflow works and how it is set up. Creator says the whole workflow is open source.
- Method: take the full transcript and every link mentioned, hand them to Claude, and have Claude replicate the setup.
- Kun built several local open-source tools that must normally be installed one by one; the creator made one script that installs everything.
- Creator offers the video link and his files by comment; the on-screen part is just him talking (no details of the setup are shown in the frames).
- The spoken translation says "Altassian" for Atlassian and "kuan" for Kun; commenters correct the name to **Kun Chen**.

## Details
**Tools & links mentioned**
- From the creator's pinned-style comments: a Google Drive folder of Mac-only scripts (link in comments; several commenters say the links do not work) and the YouTube video `https://www.youtube.com/watch?v=iQyg-KypKAA`.
- A commenter mentions installing "wezterm and firstmate" from the video; another asks whether WezTerm and a font are really needed.

**How to apply**
1. Watch Kun Chen's video, grab its transcript and links.
2. Ask Claude to reproduce the setup on your machine; install tools via a script rather than one by one.
3. Review any third-party install script before running it.

## Filled in from research
A ByteByteGo post by Kun describes his setup (the post does not give repo URLs, only his GitHub profile [github.com/kunchenguid](https://github.com/kunchenguid)):
- **Tools he built (open source):** `gnhf` (long-running overnight orchestrator, each step in fresh context, rollback of failed attempts, token budgets); `no-mistakes` (validation pipeline: rebase, review, end-to-end tests, lint fixes, opens a PR, watches CI); `treehouse` (pool of git worktrees for parallel tasks); Lavish Editor (`npx lavish-axi`, renders agent plans as interactive HTML).
- **Third-party tools:** WezTerm, tmux, Claude Code and OpenCode, Neovim plugins (oil.nvim, neogit, snacks.nvim), OpenSuperWhisper (local voice input), Tailscale and mosh for phone access.
- **Workflow:** speak the task, plan, implement (hand big jobs to gnhf, parallel tasks in separate worktrees and tmux windows), validate with no-mistakes, and work remotely from a phone. He reportedly manages 5 to 10 tasks at once.
Source: [An Ex-Meta L8's Agentic Engineering Setup (ByteByteGo)](https://blog.bytebytego.com/p/an-ex-meta-l8s-agentic-engineering). A podcast listing dated 20 June 2026 also credits Kun Chen with "L8 Principal's Agentic Engineering Workflow" ([Podwise](https://podwise.ai/episodes/8278241)). Search results mention a "firstmate" repo but attribute it inconsistently, so it is not confirmed as Kun's.

## Review 2026-11-27
- `firstmate` is confirmed as Kun's own repo: [kunchenguid/firstmate](https://github.com/kunchenguid/firstmate), about 9k stars, described as "Talk to one agent. Ship with a crew."
- The other tools named above are public under the same account: [gnhf](https://github.com/kunchenguid/gnhf), [no-mistakes](https://github.com/kunchenguid/no-mistakes), [treehouse](https://github.com/kunchenguid/treehouse) and [lavish-axi](https://github.com/kunchenguid/lavish-axi).
- The creator's Mac scripts are still unchecked.
