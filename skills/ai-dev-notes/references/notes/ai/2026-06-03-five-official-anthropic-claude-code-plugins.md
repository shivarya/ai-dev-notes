---
title: Five official Anthropic Claude Code plugins worth installing
summary: A ranked list of five Anthropic-built Claude Code plugins (commit-commands, hookify, claude-code-setup, pr-review-toolkit, feature-dev) and what each does.
tags: [claude-code, plugins, hooks, code-review, devswarm, git-workflow]
source_url: https://www.instagram.com/reel/DZG-2jlN7hu/
author: "@codenameposhan"
posted: 2026-06-03
use_when: setting up Claude Code on a new repo; wanting automatic commits and PRs, PR review, or a guided feature workflow; the agent repeats a mistake that a hook could stop
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
The creator ranks five official Anthropic plugins for Claude Code. The reel is also a promo for DevSwarm, which the creator used to run them across several branches in parallel.

## Key points
- **5. commit-commands**: commits changes, pushes, and opens the PR so you do not write commit messages by hand.
- **4. hookify**: when Claude keeps doing something you do not want, hookify turns that mistake into a hook so it cannot happen again.
- **3. claude-code-setup**: drop it into any repo; it scans the codebase and recommends which hooks, skills, MCP servers and subagents to use.
- **2. pr-review-toolkit**: several specialised reviewers instead of one pass, covering tests, types, error handling and code quality.
- **1. feature-dev**: called the most impressive; explores the codebase, plans the implementation, reviews the changes and helps ship the feature end to end.
- The on-screen demo shows claude-code-setup (its "claude-automation-recommender" skill) listing the project's `.claude` folder and reading `package.json`, in a DevSwarm workspace.
- Sponsor angle: DevSwarm runs these in parallel across branches with isolated VS Code environments (devswarm.ai or the creator's bio link).

## Details
**Tools & links mentioned**
- Official plugins: commit-commands, hookify, claude-code-setup, pr-review-toolkit, feature-dev
- DevSwarm (devswarm.ai), a paid-promotion style mention

**How to apply**
1. In Claude Code run `/plugin` to browse the marketplace and install the ones you want.
2. Run claude-code-setup first on a new repo to see what automation it suggests.

Note: "most used" is the creator's claim, not backed by figures in the reel.

## Filled in from research
- claude-code-setup installs with `/plugin install claude-code-setup@claude-plugins-official` per a secondary blog; it is read-only and its skill is `claude-automation-recommender`. Sources: [Claude plugin listing](https://claude.com/plugins/claude-code-setup), [skill listing](https://claudeskills.info/skills/anthropics/claude-plugins-official/claude-automation-recommender/).
- Anthropic's plugins live in the [claude-plugins-official](https://github.com/anthropics/claude-plugins-official) repo; the general install form is `/plugin install <name>@<marketplace>`. I could not confirm the other four plugins' descriptions from a primary page, so the one-line summaries above are the reel's.

## Review 2026-11-27
- All five plugins are confirmed in Anthropic's official marketplace (`claude-plugins-official`), and their descriptions there match the reel:
  - commit-commands: commit, push and PR creation.
  - hookify: builds hooks from conversation patterns or explicit rules, defined in markdown files.
  - claude-code-setup: recommends hooks, skills, MCP servers and subagents.
  - pr-review-toolkit: review agents for comments, tests, error handling, type design, code quality and simplification.
  - feature-dev: agents for codebase exploration, architecture design and quality review.
- Install each with `/plugin install <name>@claude-plugins-official`. Source: [anthropics/claude-plugins-official marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)
