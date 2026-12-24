---
title: Ten Claude Code habits that make newer models worse, and /doctor prompt-audit to find them
summary: Newer Claude models do better with goals than with step-by-step scripts, forced subagents, per-step reviewers or "think step by step" rules, and /doctor prompt-audit flags these outdated rules in CLAUDE.md, rules and skills.
tags: [claude-code, claude-md, prompt-audit, harness-audit, claude-api-skill, doctor, context-engineering, tokens, subagents, effort]
source_url: https://www.instagram.com/reel/DgysXjqAazw/
also_from: [https://www.instagram.com/reel/DgxH4rxunr3/, https://www.instagram.com/reel/DhJMZL1MOdr/]
author: "@chase.h.ai"
posted: 2026-12-11
use_when: cleaning up or writing a CLAUDE.md, AGENTS.md, rules or skills; Claude Code feels expensive or over-cautious after a model upgrade; deciding whether to force subagents or add review steps
accuracy: mostly-right
reviewed: 2026-12-24
---

## TL;DR
Chase (@chase.h.ai) summarises an Anthropic article on ten habits that make current Claude models work worse or cost more. Most of these habits were added to make up for weaknesses in older models. The fix he points to is `/doctor prompt-audit`, which scans your Claude Code setup for rules the model has outgrown. A second reel (a commenter) covers the same release more briefly and adds a harness audit. It gates the "skill" behind a comment.

## Key points
1. **Scripting every step.** Give a goal and say what a correct result looks like. Claude Code cut more than 80% of its own system prompt with no loss on coding evals.
2. **Narrow tools.** The reel says Fable 5.2 finished the Fermat formalisation faster and more cheaply with plain Git and SQL than Fable 5.1 did with narrow custom tools.
3. **Forcing subagents:** +55% cost per ticket, no gain.
4. **Rules without a reason.** Drop rules that only made sense for older models.
5. **A reviewer on every step:** +89% cost, no better accuracy. Review the end result instead.
6. **"Double-check your work":** +23% cost, no gain.
7. **"Think step by step":** not needed any more.
8. **Severity tags** (IMPORTANT, CRITICAL, MUST) do not change effort and only add cost. Use the effort setting instead.
9. **Not stating resources.** Without a time, usage or token budget Claude tends to be conservative.
10. **Budgets that are too small:** 6,000 tokens resolved 41% of late-shift tickets, against 100% with 40,000.

## Details
**Tools & links mentioned**
- `/doctor prompt-audit`: audits your instruction files and reports what to modernise.
- Harness audit (second reel): checks hooks and skills.

**How to apply**
- Run `/doctor prompt-audit` in each project and in `~/.claude`. Keep any rule that carries a *reason* the model cannot infer, such as security, approvals, deploy steps or private-data limits.
- Replace "IMPORTANT/MUST" wording with a one-line reason.
- Stop forcing subagents or per-step reviews unless a task really needs them.

**Comments:** several commenters push back ("if you let Claude do what it wants it will mess up"). That is a fair caution for safety rules. It applies less to style and process rules.

## Filled in from research
- `/doctor prompt-audit` checks CLAUDE.md, AGENTS.md, rules and skills for stale facts, contradictions and dated wording. It needs Claude Code 2.1.283 or later, and `/checkup prompt-audit` is an alias. Plain `/doctor` checks your installation instead. [flaviocopes.com](https://flaviocopes.com/claude-code-prompt-audit/)
- Anthropic's post on context engineering for Claude 5 models is the source of the "cut 80% of the system prompt" claim. [claude.com blog](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models), [The New Stack on the harness audit](https://thenewstack.io/anthropic-claude-harness-audit/)
- Caveat: "no measurable loss" refers to Anthropic's own coding evals. Nothing shows that the audit can tell a security rule from an outdated one, so review its suggestions before accepting them. [Futurum](https://futurumgroup.com/insights/anthropics-80-prompt-cut-shows-ai-creating-its-own-technical-debt/)

## Update 2026-12-24 (from @themiguelbarbosa)
A third reel ([DhJMZL1MOdr](https://www.instagram.com/reel/DhJMZL1MOdr/)) points to the same audit inside Anthropic's free, official **claude-api** skill rather than `/doctor`:
1. Add the skill to Claude Code ("two lines, from Anthropic's own skills repo").
2. In your project, type `/claude-api prompt-audit`.
3. It reads CLAUDE.md, skills, commands and subagents and flags old habits: shouting in capitals, long "never do this" lists, padding, and rules that contradict each other.
4. The report gives the file and line of every finding and a proposed fix. It edits only when you ask.
For your own agent code, `/claude-api harness-audit` checks the code around the model too. The reel gates its setup guide behind commenting "SMART" (not read; the comments file held nothing useful).

**Filled in from research (2026-12-24)**
- Confirmed in the official skill: the `claude-api` SKILL.md in [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/claude-api) lists `prompt-audit` (prompts, tool descriptions, skills, CLAUDE.md, rule files, commands, subagents; report with `file:line`, pattern, why it is obsolete, confidence, plus a proposed diff; applies edits only if asked) and `harness-audit` (loop limits, tools, context management, sub-agents, injected reminders, request settings). Both run without stopping to ask and state their assumptions in the report.
- The two install lines, from the repo's marketplace (the `claude-api` plugin):
  ```text
  /plugin marketplace add anthropics/skills
  /plugin install claude-api@anthropic-agent-skills
  ```
- Recent Claude Code builds also bundle `/claude-api` (the 2.1.352 changelog mentions adding Rust to it), so check whether `/claude-api prompt-audit` already works before installing. [Claude Code v2.1.352 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)
- Related: [Claude Code 2.1.352, /code-review --stack and moving hard rules into settings](2026-12-18-claude-code-2-1-352-code-review-stack-and-rules-into-settings.md).
