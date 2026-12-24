---
title: Claude Code 2.1.352 adds /code-review --stack, and the advice to move must-never-break rules out of CLAUDE.md into deny rules and hooks
summary: Claude Code 2.1.352 can review a whole stack of branches in one run with findings grouped by branch, and current guidance says to write CLAUDE.md rules as plain sentences with a reason while putting hard limits in settings deny rules and hooks, because auto mode caught far more planted dangerous commands than people did.
tags: [claude-code, code-review, stacked-branches, claude-md, permissions, deny-rules, hooks, auto-mode, prompt-audit]
source_url: https://www.instagram.com/reel/DhFo5Jbi6w2/
author: "@quickbyteai"
posted: 2026-12-18
use_when: reviewing stacked pull requests with Claude Code; cleaning up a CLAUDE.md full of IMPORTANT/MUST rules; deciding what belongs in CLAUDE.md versus settings.json deny rules and hooks
accuracy: verified
reviewed: 2026-12-24
---

## TL;DR
Version 2.1.352 shipped with, the reel says, 112 CLI changes. The headline is `/code-review --stack`. The same day the Claude Code team rewrote its best practices for long sessions: "best practices move from the prompt to your setup".

## Key points
1. `/code-review --stack` reviews a whole stack of branches in one run and groups findings by branch.
2. ALL-CAPS "IMPORTANT" and "MUST" rules in CLAUDE.md now backfire, because newer models apply them too widely. Keep the rule, but write it as a normal sentence and say why it exists.
3. Rules that must never break go into **deny rules and hooks**, not into the prompt.
4. In the team's study, only 14% of people caught a planted dangerous command; auto mode blocked 89%.
5. The reel's closing advice: run `/doctor prompt-audit` and let the setup do the work.

## Details
**How to apply**
- Review: on a stacked-PR branch, run `/code-review --stack`; add `--comment` to post each finding on its own branch's PR.
- Hard limits: add a `permissions.deny` entry in `.claude/settings.json` (or a PreToolUse hook that exits with code 2) for each rule that must never break, and keep only the reasoning in CLAUDE.md.

## Filled in from research
- Release notes confirm: "Added `/code-review --stack` to review a branch and those it is stacked on in one run, with findings grouped by branch. With `--comment`, each finding goes to its own branch's pull request." The same release added deny and ask rules on **one parameter of an MCP tool**, for example `mcp__github__create_pull_request(repo:acme*)`, and a `pluginRedirects` managed setting. [v2.1.352 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.352), [Classmethod summary](https://dev.classmethod.jp/en/articles/20261218-cc-updates-v2-1-352/)
- The 14% / 89% figures trace to Anthropic's auto-mode write-up: in its test, people caught about 14% (13.6%) of clearly dangerous commands, against about 89% for auto mode. They are Anthropic's own test numbers, and about one in ten bad commands still got through, so auto mode should not be the only safeguard. [Anthropic engineering: auto mode](https://anthropic.com/engineering/claude-code-auto-mode), [MindStudio](https://www.mindstudio.ai/blog/claude-code-new-workflow-rules/)
- Deny rules are checked before auto mode. The permissions docs note they do not confine what shell commands write; use the sandbox for that. [Claude Code permissions](https://code.claude.com/docs/en/permissions)
- Related: [ten habits that make newer models worse, and the prompt audits](2026-12-11-prompt-audit-ten-habits-that-make-claude-code-worse.md).
