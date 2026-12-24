---
title: Hub - agents, multi-agent setups and harness engineering
summary: Compares the saved material on building and running AI agents, from learning resources to multi-agent coding setups and their risks.
tags: [hub, agents, harness-engineering, multi-agent, context-engineering]
use_when: building an AI agent or long-running coding agent; running several Claude Code agents in parallel; designing agent memory, context or approval flows
updated: 2026-12-24
---
## Start here

For running parallel coding agents, start with the **lead agent + helpers in git worktrees + one shared task file** pattern ([The lead-agent harness pattern - one lead, helpers in git worktrees, one shared task file](../notes/ai/2026-11-19-lead-agent-and-helpers-in-worktrees-harness-pattern.md)). It needs no new tools, because Claude Code supports worktrees natively. For understanding *why* it works, read the two Anthropic articles in [Three things to read to get good at harness engineering](../notes/ai/2026-05-22-three-reads-for-harness-engineering.md). Frameworks like Claude-Flow/Ruflo and Munder Difflin are optional extras with security caveats.

## Compared

The accuracy column comes from each note's review.

| Item | What it's for | Accuracy | Note |
|---|---|---|---|
| Lead + helpers + task file | parallel Claude Code work, overnight runs | mostly-right | [note](../notes/ai/2026-11-19-lead-agent-and-helpers-in-worktrees-harness-pattern.md) |
| One agent + playbooks | simpler than many agents | mostly-right | [note](../notes/ai/2026-09-16-one-agent-plus-playbooks-instead-of-many-agents.md) |
| Chief-of-staff thread + fast mode | one main agent hands off to background threads; cut context switching | mostly-right | [note](../notes/ai/2026-11-13-context-switching-while-claude-works-fast-mode-and-chief-of-staff-thread.md) |
| Anthropic harness + context articles | the theory behind long-running agents | verified | [note](../notes/ai/2026-05-22-three-reads-for-harness-engineering.md) |
| Harness-engineering course | make Claude Code/Codex finish tasks reliably | mostly-right | [note](../notes/ai/2026-05-20-free-course-learn-harness-engineering.md) |
| Context-engineering rules | judgment over rules, progressive disclosure | verified | [note](../notes/ai/2026-08-06-new-rules-of-context-engineering-claude-5.md) |
| Maven agentic-AI lessons | intro, enterprise design, agent evals | verified | [note](../notes/ai/2026-01-24-three-free-maven-lessons-on-agentic-ai.md) |
| Kun Chen's workflow | WezTerm/tmux multi-agent setup (Mac scripts) | mostly-right | [note](../notes/ai/2026-07-02-kun-chen-agentic-coding-workflow-replicated.md) |
| Claude-Flow / Ruflo | agent swarms with shared memory (security caveats) | mostly-right | [note](../notes/learning/2026-02-27-claude-flow-60-agents-in-parallel-with-security-caveats.md) |
| Munder Difflin | 2D virtual office for coding agents | mostly-right | [note](../notes/ai/2026-08-18-munder-difflin-virtual-office-for-coding-agents.md) |
| Code Mode / programmatic tool calling | agents write one script instead of many tool calls | verified | [note](../notes/ai/2026-11-20-cloudflare-code-mode-and-programmatic-tool-calling.md) |
| Agentic search vs RAG | why coding agents grep and read instead of using a vector index | verified | [note](../notes/ai/2026-12-04-why-coding-agents-use-agentic-search-instead-of-rag.md) |
| Verifiers gate "done" | write tests first; the agent may report done only when all pass | mostly-right | [note](../notes/ai/2026-11-30-five-tip-claude-setup-model-split-html-explanations-verifiers-two-agents.md) |
| Comment cleanup for agents | "excuse" comments spread hacks; ADRs plus one-line pointers | mostly-right | [note](../notes/ai/2026-12-01-matt-pocock-delete-code-comments-prompt-and-the-catch.md) |
| Shared cloud file system | one live folder for people, agents and sandboxes (Durable Object + R2) | mostly-right | [note](../notes/ai/2026-10-08-shared-cloud-file-system-for-agents-and-teammates.md) |
| mobile-agent-testers | 20 Claude Code agents test an app on simulated phones | verified | [note](../notes/ai/2026-11-24-mobile-agent-testers-claude-code-agents-test-app-on-20-phones.md) |
| Approval fatigue | why rubber-stamping agent prompts fails | mostly-right | [note](../notes/ai/2026-09-28-human-in-the-loop-approval-fatigue.md) |
| Auto mode + deny rules | in Anthropic's test people caught 14% of planted dangerous commands, auto mode 89%; hard limits go in deny rules and hooks | verified | [note](../notes/ai/2026-12-18-claude-code-2-1-352-code-review-stack-and-rules-into-settings.md) |
| Eight layers around an LLM | production checklist for a company assistant | mostly-right | [note](../notes/ai/2026-10-28-eight-layers-around-an-llm-for-company-ai.md) |
| Make/Zapier vs n8n vs Python | choosing an automation level | mostly-right | [note](../notes/learning/2025-12-11-three-levels-of-ai-automation-make-n8n-python.md) |

## Overlaps and conflicts

- For a single agent, the one agent + playbooks idea ([note](../notes/ai/2026-09-16-one-agent-plus-playbooks-instead-of-many-agents.md)) is a simpler alternative to multi-agent setups, but it is an unsourced opinion piece.
- Claude-Flow (Feb) and Ruflo (May) were the same project; merged into one note.
- The lead-agent pattern and Kun Chen's setup solve the same problem; the lead-agent one is tool-free and works on Windows.
- The chief-of-staff thread is the same "one lead, many helpers" idea seen from the human side (focus); the lead-agent note is the concrete setup.
- The shared cloud file system targets cloud sandboxes and large files; for local parallel agents, git worktrees remain the simpler route.

## Open gaps

- Anthropic's primary page for the "Thousand-Agent Harness" figures was not found.
- Which memory paper the harness-reads creator meant is unconfirmed.
