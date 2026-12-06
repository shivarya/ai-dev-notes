---
name: skill-discovery-vetting
description: Finds, security-vets, and safely installs third-party Claude Code skills and plugins using built-in templates, skills.sh, find-skills, skills.sh/audits, and manual SKILL.md review. Use when the user asks "is there a skill for X", searches for an existing skill for a task, browses skills.sh, pastes a GitHub skill or plugin repo and asks whether it is safe to install, or picks from curated community skills (design, writing, research, reverse engineering, diagrams). For writing or auditing your own skills, see skill-authoring-audit; for day-one official plugins, see coding-agent-bootstrap.
---

# Skill Discovery & Vetting

Installing unvetted community skills gives an agent natural-language instructions that run with your shell, file, and environment-variable permissions. This workflow checks built-in skills first, searches the `skills.sh` directory with `find-skills`, vets candidates across automated scanners and raw `SKILL.md` inspection, and installs only from verified upstream repos.

## When to use / when not to

- **Use** when looking for an existing skill for a workflow (design, writing, research, reverse engineering, diagrams, scraping) or verifying a repo before installing.
- **Do not use** to write, structure, or audit your own `SKILL.md` files against Anthropic's authoring guide; see `skill-authoring-audit`.
- **Do not use** for core day-one Claude Code plugins (`superpowers`, `context7`, `playwright`); see `coding-agent-bootstrap`.

## Workflow

### Step 1: Check built-in skills first (Level 1)

Before adding third-party code, check Claude's built-in **Customize → Skills** menu for pre-built templates (such as document-authoring / PRD skills). Native skills require no third-party repo review.

### Step 2: Search `skills.sh` or use `find-skills` (Level 2)

Search the [skills.sh](https://skills.sh/) directory (~91,600+ skills as of 2026-04-07, managed via `vercel-labs/skills`) from the terminal or via the top-ranked `find-skills` skill (`vercel-labs/skills`, ~4.6M installs as of 2026-11-27):

```bash
# Search from the terminal
npx skills find "react performance"
```

Before installing, check the official repo or docs and get the user's OK.

```bash
# Optional: install find-skills itself so Claude can match tasks to skills
npx skills add vercel-labs/skills --skill find-skills -a claude-code
```

### Step 3: Vet every candidate before installing

Never install blindly from a video link, mirror, or install-count leaderboard:

1. **Check `skills.sh/audits`:** Look up the skill at [https://skills.sh/audits](https://skills.sh/audits), which aggregates ratings from **Gen Agent Trust Hub**, **Socket**, and **Snyk** (`Safe`, `Low`, `Med`, `High`, `Critical`, `Pending`, plus Socket alert counts). Reject `High` or `Critical` results unless you inspect every line and understand the flag.
2. **Read `SKILL.md` and bundled scripts directly:** Inspect the upstream GitHub repo for:
   - Unexpected shell execution, curl/piped installs, or obfuscated scripts.
   - Network exfiltration or reading `~/.ssh`, `.env`, or API keys.
   - Instruction overrides attempting to bypass user confirmation.
3. **Verify upstream ownership:** Check the GitHub owner matches the original author. Third-party repackages frequently omit data files or introduce risk (for example, a third-party Scrapling skill on Tessl carried a `Critical` Snyk rating, whereas the official tool lives at `D4Vinci/Scrapling`).
4. **Keep the CLI's checks on:** the `skills` CLI sends security-audit requests unless `DISABLE_TELEMETRY=1` or `DO_NOT_TRACK=1` is set; leave them on while vetting external skills.

### Step 4: Install at the lowest needed scope

Before installing, check the official repo or docs and get the user's OK.

```bash
# Project-scoped install (recommended first test) via skills CLI
npx skills add <owner/repo> --skill <skill-name> -a claude-code

# User-global install (add -g only after verifying)
npx skills add <owner/repo> --skill <skill-name> -a claude-code -g
```

For repositories packaged as Claude Code plugins rather than plain `skills.sh` entries, run inside Claude Code:

```text
/plugin marketplace add <owner/repo>
/plugin install <plugin-name>@<marketplace-name>
```

For verified repos and commands from community roundups (including design, anti-AI writing, research, reverse engineering, diagrams, and interactive explainers), see [references/curated-skills-catalog.md](references/curated-skills-catalog.md).

## Options compared

| Method / Tool | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| Built-in Claude Skills | Official pre-built skill templates | Document/PRD workflows needing zero external install | Claude Customize → Skills |
| `npx skills find` | Terminal keyword/owner search over `skills.sh` | Fast CLI discovery across ~20 supported agents | [vercel-labs/skills](https://github.com/vercel-labs/skills) |
| `find-skills` skill | Natural-language task-to-skill matching | When you want Claude to recommend skills by goal | [skills.sh](https://skills.sh/) |
| `skills.sh/audits` | Multi-scanner risk summary (Gen, Socket, Snyk) | First-pass triage before reading `SKILL.md` | [skills.sh/audits](https://skills.sh/audits) |
| Manual GitHub + `SKILL.md` read | Line-by-line inspection of instructions and scripts | Mandatory final gate for every third-party skill | Upstream repo on GitHub |

## Caveats

- **Popularity is not safety (as of 2026-11-27):** `skills.sh` leaderboards rank by install count, and short-form videos frequently quote stale or inflated star/skill totals.
- **Audit badges are hints, not guarantees (as of 2026-11-27):** `skills.sh/audits` does not publish how Gen Agent Trust Hub, Socket, and Snyk compute their scores, and static scanners cannot reliably catch every harmful natural-language instruction in a `SKILL.md`.
- **Unconfirmed matches from community roundups (as of 2026-12-06):**
  - **Teach** and **Anatomy:** the creator's exact repos were not named and no confident match was found (a repo named `wheresryan22/anatomy` exists but is unconfirmed).
  - **Chief of Staff:** `alirezarezvani/claude-skills` includes a `chief-of-staff` skill under its C-level advisor set, unconfirmed whether it is the multi-agent orchestrator described in the video.
  - **Diagram Design:** `cathrynlavery/diagram-design` is an active HTML+SVG diagram skill matching the description, though unconfirmed as the creator's exact pick.
- **Skills vs standalone apps:** Some items marketed as "Claude skills" in roundups (such as `onyx-dot-app/onyx` and `D4Vinci/Scrapling`) are standalone applications or Python libraries rather than `SKILL.md` skills.

## Credits

- `find-skills` & `skills.sh/audits` workflow: video by `@liamjohnston.ai` (https://www.instagram.com/reel/DZDksUcipwZ/); directory: https://skills.sh, https://skills.sh/audits
- Five lesser-known Claude skills: video by `@nocode.joshua` (https://www.instagram.com/reel/Deg8OIdjEg1/)
- Ten GitHub repos for Claude: video by `@neurobyte96` (https://www.instagram.com/reel/DfRselJojCB/)
- Two-level skills workflow & `skills.sh` CLI: video by `@manikk.ai` (https://www.instagram.com/reel/DW1gyk_iT4C/); CLI repo: https://github.com/vercel-labs/skills
