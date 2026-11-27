---
title: dotclaude, an open-source setup kit for your .claude folder
summary: A GitHub kit with one setup command that configures a project's .claude folder with safety hooks, parallel review agents, rules and skills; install via the Claude Code plugin marketplace.
tags: [claude-code, dotclaude, hooks, agents, skills, setup, devswarm]
source_url: https://www.instagram.com/reel/DYOHeVLPqzN/
author: "@codenameposhan"
posted: 2026-05-12
use_when: setting up Claude Code in a new project; deciding what goes in .claude; adding safety hooks (no force push, no committing .env); adding code review agents
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
The creator built dotclaude, the setup he wished he had on day one. A single command reads your project, works out the stack and configures the .claude folder for it.

## Key points
- One setup command (shown as /setup, written in the repo as `/setupdotclaude`) configures .claude for your project.
- **Safety hooks:** block force-pushing to main, committing .env, and destructive commands.
- **Review agents** run in parallel on every change: bugs, security, performance.
- **Rules** keep Claude consistent across the project; **skills** give reusable workflows and context.
- Open source at github.com/poshan0126/dotclaude. The creator also promotes DevSwarm (parallel branches in isolated VS Code environments, devswarm.ai); the post carries the hashtag #devswarm, so treat it as partly promotional.

## Details
**Tools & links mentioned:** dotclaude, DevSwarm.

## Filled in from research
Source: [poshan0126/dotclaude](https://github.com/poshan0126/dotclaude) (MIT).
- **Install:** `/plugin marketplace add poshan0126/dotclaude`, then `/plugin install setupdotclaude@dotclaude`, then run `/setupdotclaude` in your project; it proposes a plan and copies only approved components. Restart Claude Code afterwards. Manual route: copy settings.json, rules, skills, agents and hooks into `.claude/` and CLAUDE.template.md to CLAUDE.md.
- **Contents:** 7 agents (code-reviewer, silent-failure-hunter, pr-test-analyzer, security-reviewer, performance-reviewer, frontend-designer, doc-reviewer); 6 rules; 8 hooks (dangerous commands, secret scan, protected files, large files, format on save, auto-test, session start, notifications); 14 skills including /debug-fix, /ship, /pr-review, /tdd and /spec.
- Review the hooks before installing; they run on your machine.
