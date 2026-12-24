---
name: agent-instructions-authoring
description: Writes, structures and trims CLAUDE.md and AGENTS.md files and harness verification rules for Claude Code and other coding agents. Use when writing a new project's CLAUDE.md or AGENTS.md, reviewing what /init generated, pruning an overgrown CLAUDE.md, applying Karpathy's four coding principles or Anthropic's Claude 5 context-engineering rules, running /doctor prompt-audit or /claude-api prompt-audit to find rules a newer model has outgrown, moving must-never-break rules into settings deny rules and hooks, stopping an agent from guessing, over-engineering or declaring "done" too early, or adding verifier-first completion gates. For model splits and token costs, see token-budget; for reusable SKILL.md packages, see skill-authoring-audit.
---

# Author and Trim CLAUDE.md and Agent Harnesses

Write lean `CLAUDE.md` and `AGENTS.md` files that keep frontier coding models sharp instead of drowning them in micromanagement. Combine Anthropic's context-engineering rules, Karpathy's four coding-discipline principles, harness-engineering boundaries, and verifier-first completion gates so agents stay focused, make surgical edits, and prove work passes before stopping.

## When to use / when not to

**Use when:**
- Creating a `CLAUDE.md` or `AGENTS.md` for a new or existing codebase.
- Trimming a bloated `CLAUDE.md` that repeats obvious rules or stores stale session memories.
- Auditing an existing setup after a model upgrade, when Claude feels slow, expensive or over-cautious.
- Stopping an agent from guessing, over-engineering, editing unrelated code, or declaring victory early.
- Adding verifier-first completion gates or HTML explanation rules.

**Do not use when:**
- Installing starter plugins or `.claude` setup kits—see `coding-agent-bootstrap`.
- Building or auditing reusable `SKILL.md` packages—see `skill-authoring-audit`.
- Optimizing token usage across sessions or `/advisor` cost tradeoffs—see `token-budget`.
- Designing interactive HTML review artifacts in depth—see `interactive-html-output`.

## Steps and decision rules

### 1. Keep `CLAUDE.md` lightweight and apply the deletion test

Per Anthropic's Claude 5-era context-engineering guidance, over-constraining strong models hurts performance and wastes always-loaded tokens:

1. **Describe only what cannot be inferred** from the repo tree: what the repository is for, key commands (build/test/lint), and genuine codebase gotchas. `/init` drafts a starting `CLAUDE.md`; run the deletion test (step 5) on its output.
2. **Use progressive disclosure**: move long checklists, workflows, and domain rules into on-demand skills or reference files rather than front-loading them in `CLAUDE.md`.
3. **Give judgment and clean interfaces, not rule dumps or few-shot examples**: state intent, boundaries, and tool schemas clearly; avoid repeating instructions across tool descriptions and `CLAUDE.md`.
4. **Leave session learnings to Auto Memory**: let Claude write discoveries to its project `MEMORY.md` (managed with `/memory`) instead of cluttering `CLAUDE.md` with manual `#` notes.
5. **Run the line-by-line deletion test**: ask *"Would a strong model behave worse without this line?"* If no, delete it. Claude Code's memory docs suggest keeping each `CLAUDE.md` under 200 lines; move rules that matter only for part of the codebase into path-scoped `.claude/rules/` files.

### 1b. Audit an existing setup with `/doctor prompt-audit`

Built-in since Claude Code 2.1.283 (alias `/checkup prompt-audit`). It reads `CLAUDE.md`, `AGENTS.md`, rules, skills and subagents and reports stale facts, contradictions and wording written for older models, with a proposed diff. Nothing changes until you accept an edit. Plain `/doctor` checks the installation instead.

1. Run `/doctor prompt-audit` in the project, and once for `~/.claude`. Pass a path to audit one file or skill.
2. Go through the suggestions one at a time. Typical outdated habits it targets:
   - step-by-step scripts where a goal plus "what a correct result looks like" would do;
   - forced subagents, or a reviewer after every step (review the end result instead);
   - "double-check your work" and "think step by step" lines;
   - IMPORTANT / MUST / CRITICAL tags (use the effort setting, or give a one-line reason);
   - no stated budget (time, usage or tokens), which makes the model overly cautious.
3. Keep every rule that carries a reason the model cannot infer: security, approvals, deploy steps, private-data limits. The audit cannot reliably tell those from outdated rules.
4. Same audit, other entry point: Anthropic's official `claude-api` skill has `/claude-api prompt-audit` (CLAUDE.md, skills, commands, subagents; report with `file:line` plus a proposed diff, edits only on request) and `/claude-api harness-audit` for your own agent code (loop limits, tool results, context management, injected reminders). Recent Claude Code builds bundle it; otherwise `/plugin marketplace add anthropics/skills`, then `/plugin install claude-api@anthropic-agent-skills`.

### 1c. Move must-never-break rules out of CLAUDE.md into settings

Prose rules are advice; settings are enforced. Since the Claude 5-era guidance ("best practices move from the prompt to your setup"):

1. Rewrite ALL-CAPS IMPORTANT/MUST lines as plain sentences that say why the rule exists; newer models apply shouted rules too widely.
2. For anything that must never happen (pushing to production, deleting data, touching secrets), add a `permissions.deny` (or `ask`) rule in `.claude/settings.json`, or a `PreToolUse` hook that exits with code 2. Since Claude Code 2.1.352 a rule can target one MCP tool parameter, for example `mcp__github__create_pull_request(repo:acme*)`.
3. Keep only the reason in `CLAUDE.md`. Deny rules do not confine where shell commands write; use the sandbox for that.
4. Why: in Anthropic's auto-mode test, people caught about 14% of planted dangerous commands and auto mode about 89%, so neither human approval nor the classifier alone is a safeguard; layer deny rules, hooks and the sandbox.

### 2. Add behavioral guardrails (Karpathy's four principles)

When an agent guesses requirements, bloats APIs, or touches unrelated files, add or install the four principles from `multica-ai/andrej-karpathy-skills`:

- **Think Before Coding**: state assumptions explicitly, surface ambiguity and tradeoffs, and push back when a simpler approach exists.
- **Simplicity First**: write the minimum code needed; no speculative abstractions or unrequested flexibility.
- **Surgical Changes**: modify only what the task requires; match existing style and report unrelated dead code instead of deleting it unasked.
- **Goal-Driven Execution**: convert tasks into verifiable checks (such as a failing test first) and iterate until they pass.

Before installing, check the official repo or docs and get the user's OK.

```text
/plugin marketplace add forrestchang/andrej-karpathy-skills
/plugin install andrej-karpathy-skills@karpathy-skills
```

Or review and append the raw file per project (`forrestchang/andrej-karpathy-skills` redirects to `multica-ai/andrej-karpathy-skills`):

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/forrestchang/andrej-karpathy-skills/main/CLAUDE.md
```

### 3. Enforce verifier-first completion gates and harness structure

Prevent "fake done" states by anchoring `CLAUDE.md` to objective checks and state files:

- **Completion gate**: before implementing, write verifier test suites covering core paths and edge cases (e.g., `auth.verifier.ts`, `payments.verifier.ts`, `api.verifier.ts`, `edge-cases.verifier.ts`), then add this rule to `CLAUDE.md`:

```markdown
## Definition of done
Do not report a task as complete until the verifier suite (`npm test`) passes; include the test output.
```

- **Rich specs & explanations**: for complex specs or unfamiliar systems, ask for an HTML mockup or HTML animation rather than prose alone (keep HTML explanations selective—they consume extra tokens).
- **Cross-agent review**: for production-risk changes, run a second model or coding agent (e.g., Codex or Gemini) as an independent reviewer after verifiers pass.
- **Full harness scaffolding**: for long-horizon tasks that lose continuity, follow `walkinglabs/learn-harness-engineering` (14 lectures, 8 projects, MIT license) or inspect its `skills/harness-creator/` skill (`AGENTS.md`, `feature_list.json`, `init.sh`, verification scripts):

```bash
# generic skills-CLI form; the course README gives no install command, so check the repo first
npx skills add walkinglabs/learn-harness-engineering --skill harness-creator
```

### 4. Model split (pointer)

One source tip is "strong model plans, cheaper model executes". Configure that in settings, not in `CLAUDE.md`: see `token-budget` for `opusplan`, `/advisor` and `CLAUDE_CODE_SUBAGENT_MODEL`.

## Options compared

| Resource | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| Anthropic Context Engineering rules | Trimming prompts, progressive disclosure, Auto Memory | Auditing an existing `CLAUDE.md` for Claude 5-era models | [Anthropic blog (Jul 2026)](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models) |
| `andrej-karpathy-skills` | Four concise behavioral rules in one `CLAUDE.md`/plugin | Stopping over-engineering, guessing, and out-of-scope edits | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) |
| `learn-harness-engineering` | 14-lecture course + `harness-creator` templates (`AGENTS.md`, `init.sh`, state) | Multi-session or long-running autonomous builds | [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) |
| Claude Code Memory docs | Scopes (`./CLAUDE.md`, `~/.claude/CLAUDE.md`), `/memory`, Auto Memory | Checking exact file hierarchy and Auto Memory limits | [Claude Code Memory docs](https://code.claude.com/docs/en/memory) |

## Caveats

- **Read before appending**: always inspect downloaded `CLAUDE.md` templates or `harness-creator` scripts before dropping them into a repository.
- **Auto Memory caps (as of 2026-12-06)**: Claude Code loads up to the first 200 lines or 25 KB of `MEMORY.md` at session start; keep persistent project truths in `CLAUDE.md` and toggle Auto Memory via `/memory`. The old `#` shortcut for appending notes to `CLAUDE.md` is no longer the recommended route (per the Claude 5 context-engineering post).
- **Unpublished snippets**: one source video did not show its `settings.json` or full `CLAUDE.md`; the verifier rule above is a paraphrase, not the creator's text.
- **Cost of cross-agent review**: keeping a second coding subscription adds cost; a pay-as-you-go API or free tier may be enough for occasional reviews.
- **Prompt-audit cost figures are second-hand (as of 2026-12-13)**: the per-habit numbers quoted in the source video (+55% cost for forced subagents, +89% for per-step reviewers, +23% for "double-check") were not checked against Anthropic's original post; treat them as unverified. The "80% of the system prompt cut with no loss" claim refers to Anthropic's own coding evals.
- **"Never read the code" is a slogan**: even with HTML explanations and verifier suites, review diffs before shipping to production.

## Credits

- Learn Harness Engineering course: video by `@builders.central` (https://www.instagram.com/reel/DYjWsOZThR5/); repo: [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering)
- Andrej Karpathy's four principles skill: video by `@techie007.dev` (https://www.instagram.com/reel/DZQtxtsT_ED/); repo: [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)
- New rules of context engineering (Claude 5): video by `@therobertta` (https://www.instagram.com/reel/DbtN_PdkdcV/); post by Thariq Shihipar: [The new rules of context engineering for Claude 5 generation models](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models)
- Minimal five-tip setup (model split, HTML explanations, verifiers, cross-agent review): video by `@techie007.dev` (https://www.instagram.com/reel/DgVxD_RyVY9/); docs: [Claude Code Memory](https://code.claude.com/docs/en/memory), [Model configuration](https://code.claude.com/docs/en/model-config), [Advisor](https://code.claude.com/docs/en/advisor)
- Moving hard rules into deny rules and hooks (Claude Code 2.1.352): video by `@quickbyteai` (https://www.instagram.com/reel/DhFo5Jbi6w2/); sources: [v2.1.352 release notes](https://github.com/anthropics/claude-code/releases/tag/v2.1.352), [Claude Code permissions](https://code.claude.com/docs/en/permissions), [Anthropic on auto mode](https://anthropic.com/engineering/claude-code-auto-mode)
- `/claude-api prompt-audit` and `harness-audit`: video by `@themiguelbarbosa` (https://www.instagram.com/reel/DhJMZL1MOdr/); skill: [anthropics/skills claude-api](https://github.com/anthropics/skills/tree/main/skills/claude-api)
- Ten outdated habits and `/doctor prompt-audit`: video by `@chase.h.ai` (https://www.instagram.com/reel/DgysXjqAazw/); sources: [Claude Code 2.1.283 changes (Classmethod)](https://dev.classmethod.jp/articles/20260924-cc-updates-v2-1-283/), [How to audit your CLAUDE.md with /doctor prompt-audit](https://flaviocopes.com/claude-code-prompt-audit/), [Anthropic: the new rules of context engineering](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models)
