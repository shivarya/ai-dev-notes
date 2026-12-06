---
name: skill-authoring-audit
description: Authors, evaluates, and audits Agent Skills (SKILL.md and references) against Anthropic's authoring best practices, turns role research into skills with skill-creator, and measures skill lift on smaller models with Hugging Face upskill. Use when writing a new skill, asking "turn this workflow into a skill", auditing existing skills for frontmatter, line limits or nested references, fixing a skill that does not trigger, turning domain research into a skill, or benchmarking whether a skill actually improves model output. For finding and vetting third-party skills, see skill-discovery-vetting.
---

# Skill Authoring & Audit

Poorly structured skills under-trigger, bloat context, or get partially read when instructions are buried too deep. This workflow pairs two creation routes (`skill-creator` from domain research and Hugging Face `upskill` from teacher traces) with a strict audit checklist grounded in Anthropic's Agent Skills authoring best practices.

## When to use / when not to

- **Use** when drafting a new `SKILL.md`, cleaning up an existing skills folder, or testing whether a skill improves task success ("skill lift").
- **Do not use** to search for or security-vet third-party skills before installing; see `skill-discovery-vetting`.
- **Do not use** for repository-level `CLAUDE.md` rules; see `agent-instructions-authoring`.

## Part 1: Draft a new skill

### Route A: Role research into `skill-creator`

1. **Run scoped deep research:** In Claude Research, define the role narrowly (for example, `"B2B SaaS Google Ads account manager"` rather than `"marketing"`).
2. **Filter sources deliberately:** Prompt Claude to use independent third-party experts for strategy and official vendor docs for factual settings, limits, and policies, and to return all cited URLs so you can skim them first.
3. **Package as a skill:** Enable **skill-creator** in Claude (**Settings → Capabilities → Skills**) or install it in Claude Code. Before installing, check the official repo or docs and get the user's OK.
   ```text
   /plugin install skill-creator@claude-plugins-official
   ```
   Then run `/skill-creator` (or ask Claude to turn the research in the current chat into a skill). `skill-creator` is also part of the `example-skills` plugin in the `anthropics/skills` marketplace.

### Route B: Teacher-to-student generation with `upskill`

Use Hugging Face `upskill` when you want a frontier teacher model to distill a task trace into a portable `SKILL.md` + `skill_meta.json` and benchmark whether a cheaper or local student model improves. Before installing, check the official repo or docs and get the user's OK.

```bash
# Install (or run via uvx)
uv pip install upskill
uvx upskill --help

# Generate a skill from a trace and evaluate skill lift
upskill generate "<task description>" --from <trace>.md
upskill eval ./skills/<name>/ --model <model>

# Evaluate against a local OpenAI-compatible server
GENERIC_BASE_URL=http://localhost:8080/v1 upskill eval ./skills/<name>/ -m generic.<model>
```

## Part 2: Audit skills against Anthropic's guide

Check every new or existing skill against these five rules from Anthropic's public authoring guide:

1. **Frontmatter validity:**
   - `name`: max 64 characters, lowercase letters/digits/hyphens only, no `anthropic` or `claude`, gerund form recommended (e.g., `auditing-skills`).
   - `description`: max 1,024 characters, non-empty, **third person** (no `"I"` or `"you"`), stating both *what* the skill does and *when* to trigger it.
2. **`SKILL.md` under 500 lines:** Treat `SKILL.md` as an overview and table of contents; push long tables, schemas, or prompt libraries into `references/`.
3. **One-level-deep references:** Link every reference file directly from `SKILL.md`. Files linked only from another reference file risk partial reads (such as `head -100`) and missed rules.
4. **Contents list on long references:** Any reference file over 100 lines must start with a table of contents so partial reads still show where sections live.
5. **Conciseness & degrees of freedom:** Remove basics Claude already knows, add a markdown checklist for order-dependent multi-step flows, and match specificity to task fragility:

| Task fragility | Freedom level | How to write it | Example |
|---|---|---|---|
| Multiple valid paths | High ("open field") | Prose heuristics and principles | General code review |
| Standardized output | Medium | Adjustable template or example | Status or audit report |
| Fragile / high-stakes | Low ("narrow bridge") | Exact command or script, no improvisation | Database migration |

### Audit prompt (review-before-edit)

The creator's own DM-gated audit prompt was not published; use this prompt implementing the same public Anthropic criteria:

```text
Inspect every skill folder in my skills directory (do not edit any files yet).
For each skill, check against Anthropic's Skill Authoring Best Practices:
1. Frontmatter: name (<=64 chars, lowercase/digits/hyphens, no reserved words) and description (<=1024 chars, third person, says what + when).
2. SKILL.md body line count (<500 lines).
3. Reference files not linked directly from SKILL.md (must be one level deep).
4. Reference files >100 lines missing a table of contents at the top.
5. Conciseness, checklists for order-dependent workflows, and degrees of freedom matched to task fragility.

Present the findings as a single table of failures per skill. Make zero edits until I confirm which items to fix one at a time.
```

## Options compared

| Approach | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| `skill-creator` | Interactive drafting, testing, and trigger tuning | Creating a new skill from a workflow or research chat | [anthropics/skills](https://github.com/anthropics/skills) |
| Hugging Face `upskill` | Trace-to-skill generation + baseline evals | Testing whether a skill boosts small/local models | [huggingface/upskill](https://github.com/huggingface/upskill) |
| Manual / prompt audit | Structural check of existing skill folders | Maintaining or debugging under-triggering skills | [Anthropic best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) |

## Caveats

- **DM-gated prompt not published (as of 2026-11-15):** `@vibe_withkevin`'s exact audit prompt text was never publicly released; the prompt above is built directly from Anthropic's public guide.
- **Scheduled research refreshes (as of 2026-12-06):** No official Claude feature documents automated Research-to-Skill refreshes; treat scheduled refreshes as a custom setup and always inspect diffs before accepting updates so skills do not silently drift.
- **Unverified creator claims (as of 2026-12-06):** The `"over 600 experts"` outcome in `@isaac.twidale`'s video is an unverified claim with no shown output.
- **`upskill` CLI & model limits (as of 2026-11-27):** `--eval-base-url` was removed from the README in favor of `GENERIC_BASE_URL` with `-m generic.<model>`. In Hugging Face's own tests, skills added tokens without clear gain on Opus 4.5, and commenters caution that small 3-7B models struggle with long instructions (`20B+` may be needed for complex skills).

## Credits

- Auditing skills against Anthropic's guide: video by `@vibe_withkevin` (https://www.instagram.com/reel/DeQYD7-CXLk/); docs: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
- Role research to skill (`skill-creator`): video by `@isaac.twidale` (https://www.instagram.com/reel/DfRo42mE1_s/); docs: https://support.claude.com/en/articles/12599426-how-to-create-a-skill-with-claude-through-conversation, https://github.com/anthropics/skills
- Skill files & lift evals for local models (`upskill`): video by `@arnitly` (https://www.instagram.com/reel/DUGXntdjA_Y/); blog & repo: https://huggingface.co/blog/upskill, https://github.com/huggingface/upskill
