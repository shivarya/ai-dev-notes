---
title: Five Claude Code add-ons - OmniRoute, Claude Mem, Headroom, Claude Code Setup, Task Observer
summary: A list of five free add-ons for Claude Code covering free-model fallback, cross-session memory, token compression, setup recommendations and a background skill improver, with caveats from commenters about OmniRoute.
tags: [claude-code, plugins, omniroute, claude-mem, headroom, task-observer, token-saving, memory]
source_url: https://www.instagram.com/reel/Dbn6ElTvw_W/
author: "@nick_saraev"
posted: 2026-08-04
use_when: running out of Claude Code usage or tokens; Claude forgets the project between sessions; setting up Claude Code for a new codebase; looking for ways to cut context cost
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
Nick Saraev says not to use Claude Code until you have installed five plugins. Each solves one problem: running out of usage (OmniRoute), forgetting context (Claude Mem), wasting tokens (Headroom), not knowing what to configure (Claude Code Setup) and skills that never improve (Task Observer). Commenters warn that OmniRoute trades quality and privacy for free usage.

## Key points
1. **OmniRoute:** connects Claude Code to 200+ free AI API providers; when your limit runs out it switches to the next best model automatically so the session never stops. Claim: up to 1.6 billion free tokens a month (on screen: "Free-Tier Budget 1.4B / 1.6B this month").
2. **Claude Mem:** memory across every session; remembers projects and files without re-explaining.
3. **Headroom:** sits between you and the model, passes only the relevant parts and compresses the rest, for the same results with fewer tokens. The screen shows the command `headroom wrap claude` starting a local proxy on port 8787.
4. **Claude Code Setup:** described as an official Anthropic plugin that scans the codebase and recommends hooks, skills, subagents and MCP servers, and removes useless ones.
5. **Task Observer:** watches how you work, learns your style and improves your other skills in the background automatically.

## Details
**Tools & links mentioned**
- OmniRoute, Claude Mem, Headroom, Claude Code Setup, Task Observer (no URLs in the reel; links are sent by DM to commenters)

**Caveats from the comments (strangers, unverified)**
- A top comment (546 likes) relays an AI assistant's view: skip OmniRoute because prompts and code go to whichever third-party provider is free at the moment (unknown data retention), you stop getting Claude models so quality varies, and "1.6 billion" is marketing math from stacking free tiers. It calls Claude Mem legitimate but notes Claude Code now has native persistent memory.
- Another commenter: jumping from a top Claude model to a weaker one to avoid a session ending can hurt accuracy, so not for a full project.
- Another says only a couple of free providers still give real free usage, and only one with limits high enough for coding agents.

Note: do not route proprietary code through OmniRoute without checking each provider's data policy.

## Filled in from research
- **OmniRoute:** official repo [diegosouzapw/OmniRoute](https://github.com/diegosouzapw/OmniRoute), MIT, an open-source AI gateway with automatic fallback. Provider counts vary by snapshot (hundreds, 90+ with free tiers), so "200" is only roughly right. For Claude Code, `omniroute setup-claude-code` configures it (per search summary). Many forks and mirrors exist; use the official repo. Sources: [dev.to review](https://dev.to/andrew-ooo/omniroute-free-ai-gateway-with-231-llm-providers-2026-review-1bbg), [nerdzap](https://nerdzap.com/news/omniroute-open-source-ai-gateway-free-tokens/)
- **Headroom:** open-source (Apache 2.0) context-compression layer, repo [chopratejas/headroom](https://github.com/chopratejas/headroom). Install: `pip install "headroom-ai[all]"` then `headroom wrap claude`; manual alternative `headroom proxy --port 8787` with `ANTHROPIC_BASE_URL` pointed at it; `headroom unwrap <tool>` undoes it. Reported savings (60-95% on JSON, 15-20% on code) are the project's claims. Sources: [PyPI](https://pypi.org/project/headroom-ai/0.32.1/), [dev.to](https://dev.to/thegatewayguy/60-95-fewer-tokens-in-your-agent-loops-same-answers-meet-headroom-1999)
- **Task Observer:** a meta-skill by Eoghan Henn (rebelytics), repo [rebelytics/one-skill-to-rule-them-all](https://github.com/rebelytics/one-skill-to-rule-them-all). Install: `npx skills add https://github.com/rebelytics/one-skill-to-rule-them-all --skill task-observer`. It logs observations (friction, repeated mistakes) to a `skill-observations` folder for later review; it does not silently rewrite skills, despite how some coverage describes it. Works best with a line in CLAUDE.md telling Claude to invoke it at session start. Sources: [Tessl registry](https://tessl.io/registry/rebelytics/task-observer/files), [skillselion guide](https://skillselion.com/guides/task-observer-skill-claude-code-guide)
- Claude Mem and Claude Code Setup: not looked up in this pass.

## Review 2026-11-27
- OmniRoute: the repo is now [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute), and the diegosouzapw URL redirects there.
  - Install with `npm install -g omniroute`, then run `omniroute`.
  - For Claude Code the command is `omniroute configure claude`, which writes `~/.claude/settings.json`. There is no `setup-claude-code` command.
  - Its README now lists 394 providers, 140+ of them with a free offer. It puts monthly free tokens at "~11.3B as others count, ~90M real", which confirms the commenters' point that the big number is marketing math.
- Headroom: the repo is now [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom), and the chopratejas URL redirects there. The commands above have not changed.
- Task Observer, per its [README](https://github.com/rebelytics/one-skill-to-rule-them-all):
  - Install with `npx skills@1.8.1 add rebelytics/one-skill-to-rule-them-all --skill task-observer`. The licence is CC-BY-4.0, not MIT.
  - Installing alone under-triggers. It also needs the session-start hook and the CLAUDE.md activation block from `references/environments.md`.
  - It never edits your installed skills directly; you review each change, or a scheduled review stages it.
- Gap filled for Claude Mem: [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) (Apache-2.0).
  - Install with `/plugin marketplace add thedotmack/claude-mem`, then `/plugin install claude-mem`. Or run `npx claude-mem install`.
  - Memory is stored in `~/.claude-mem`.
  - Anonymous usage analytics are on by default; `npx claude-mem telemetry disable` turns them off.
- Gap filled for Claude Code Setup: it is the official `claude-code-setup` plugin. Install it with `/plugin install claude-code-setup@claude-plugins-official`. Source: [claude-plugins-official](https://github.com/anthropics/claude-plugins-official)
