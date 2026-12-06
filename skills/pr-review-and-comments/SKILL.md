---
name: pr-review-and-comments
description: Reviews large or AI-generated pull requests with an interactive visual recap (/visual-recap) and cleans up code comments with a four-pile audit (Tautology, Stale, Excuse, Decision Record) that moves rationale into ADRs while keeping one-line workaround pointers. Use when the user says "help me understand this PR", needs to review a cross-cutting diff (schema, API and UI), wants an architecture overview of a branch, wants to delete noisy, stale or "temporary" excuse comments, or notices coding agents copying hacks justified by inline comments. For bug-finding passes, use the bundled /code-review; for building against a spec, see spec-build-review-loop; for speeding up slow code, see rust-hot-path-port.
---

# PR Review and Comment Hygiene

Reviewing a large diff line by line misses its architectural shape, and leaving "temporary" excuse comments teaches coding agents to copy hacks. Use this skill to see a PR's data flow and contracts visually, then prune comments without erasing the warnings that protect fragile workarounds.

## When to use / when not to

**Use when:**
- A PR or AI-generated diff spans schemas, APIs and UI and is hard to follow in raw `git diff`.
- Coding agents keep replicating hacky patterns justified by inline comments.
- You want comments cleaned up and design decisions moved into Architectural Decision Records (ADRs).

**Do not use when:**
- You only want a bug-finding pass: Claude Code's bundled `/code-review` (alias `/review`), `/simplify` and `/security-review` cover that without installing anything.
- You need an automated spec-build-review loop before opening a PR (`spec-build-review-loop`).
- The code is correct but too slow (`rust-hot-path-port`).

## Steps

### 1. Review PRs with `/visual-recap`

`visual-recap` compiles a branch, commit or PR diff into an interactive MDX document (data-model tables, API endpoint contracts, file trees, diagrams and annotated code) rendered in the open-source Agent-Native plans app (`plan.agent-native.com`). Recaps are hosted by default; for private code use its local-files mode (`AGENT_NATIVE_PLANS_MODE=local-files`, see the skill's `references/local-files.md`).

Before installing, check the official repo or docs and get the user's OK.

1. Install the skill alone, or together with the automated PR GitHub Action (`pr-visual-recap.yml`):
   ```bash
   # Skill only
   npx skills add https://github.com/builderio/skills --skill visual-recap

   # Skill + GitHub Action workflow for every PR
   npx @agent-native/skills@latest add --skill visual-recap --with-github-action
   ```
2. Run `/visual-recap` against the target branch or PR diff.
3. Click an item or select text, choose **Agent** (inline fix or side chat) or **Human** (posted as a PR comment), and type the comment. This flow is shown in the source video; the skill README does not document it, so confirm it in your version.
4. Still inspect security-sensitive, auth and edge-case logic in the raw diff; `/visual-recap` supplements line-level review rather than replacing it.

### 2. Audit comments without erasing workaround context

Deleting comments wholesale creates a subtle failure: when the explanation for a non-obvious workaround disappears, later coding-agent runs tend to break that workaround. Run the audit one module or folder at a time (the "ratchet" approach) and keep one-line pointers.

1. Run this prompt on a single directory first:
   ```text
   Inspect every code comment in <path> and classify each into one of four categories:
   1. Tautology (repeats what the code already says) -> delete.
   2. Stale (describes outdated behaviour) -> delete.
   3. Excuse (justifies a hack or shortcut, e.g. "simplified for now") -> delete the comment and open an issue tracking the fix.
   4. Decision Record (explains a real, non-obvious architectural choice or workaround) -> move the rationale into an ADR under docs/adr/ (or link an existing issue).

   CRITICAL GUARD: Wherever removing a comment would expose a non-obvious workaround or invariant to accidental breakage, leave a one-line pointer in the code (e.g. `// Workaround: see ADR-012` or `// Invariant: see #123`).

   Estimate lines removed before editing. Optionally create a `/delete-comment` repo skill and a lint rule that bans freeform comments in <path> while exempting the pointer pattern.
   ```
2. Review the generated ADRs and filed issues before approving deletions.
3. If you enable a no-comments lint rule, whitelist the ADR/issue pointer regex so protective one-liners pass CI.

## Options compared

| Approach | What it is for | When to pick it | Official source |
|---|---|---|---|
| `visual-recap` skill vs raw diff | High-level interactive PR overview | Cross-cutting diffs (schema + API + UI) | [BuilderIO/skills](https://github.com/BuilderIO/skills) |
| `BuilderIO/agent-native` local mode vs hosted | Viewing generated MDX recaps | Local mode when code/diffs cannot leave the machine | [BuilderIO/agent-native](https://github.com/BuilderIO/agent-native) |

## Caveats

- As of 2026-12-06, `visual-recap` does not replace line-by-line security or correctness review; verify auth, validation and concurrency in the raw diff.
- The anecdote that agents broke workarounds in `13/25` runs without comments vs `2/25` with them could not be traced to a published study; treat the numbers as unverified, though keeping one-line ADR/issue pointers is good defensive practice.

## Credits

- Visual recap PR skill: video by @steve8708 (https://www.instagram.com/reel/DaTDKOGhCTc/); primary repos: [BuilderIO/skills](https://github.com/BuilderIO/skills/tree/main/skills/visual-recap), [BuilderIO/agent-native](https://github.com/BuilderIO/agent-native).
- Comment audit prompt and workaround catch: video by @cristiancruz (https://www.instagram.com/reel/DgXzxZ7o5P0/); primary sources: Matt Pocock on [X](https://x.com/mattpocockuk/status/2123798388227403983) and repost on [AI Engineer Guide](https://aiengineerguide.com/til/matt-pococks-prompt-for-removing-junk-comments/).
