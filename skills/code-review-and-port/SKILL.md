---
name: code-review-and-port
description: Guides post-implementation code review, comment hygiene, and targeted performance porting. Covers interactive visual PR recaps (/visual-recap), auditing comments into Tautology/Excuse/Stale/Decision Record while keeping one-line ADR pointers for workarounds, and profiling/porting CPU-hot functions to Rust with fast-anything. Use when reviewing pull requests or large AI-generated diffs ("help me understand this PR"), cleaning up stale or excuse comments, moving design rationale into ADRs, or speeding up slow Python, Node, PHP, Go, Ruby or Java code without a full rewrite. For building features against a spec, see spec-build-review-loop.
---

# Code Review, Comment Hygiene, and Targeted Rust Porting

Reviewing large diffs line by line misses architectural shape, leaving "temporary" excuse comments teaches coding agents to copy hacks, and rewriting whole apps for speed wastes months. Use this skill to inspect PR architecture visually, prune comments without erasing workaround warnings, and port only verified CPU bottlenecks to Rust.

## When to use / when not to

**Use when:**
- A PR or AI-generated diff spans schemas, APIs, and UI and is hard to follow in raw `git diff`.
- Coding agents keep replicating hacky patterns justified by inline comments.
- You want comments cleaned up and design decisions moved into Architectural Decision Records (ADRs).
- A script or backend service is CPU-bound and you want targeted speedup with parity tests.

**Do not use when:**
- You need an automated spec-build-review loop before PR creation (see `spec-build-review-loop`).
- You only want a bug-finding pass on the diff: Claude Code's bundled `/code-review` (alias `/review`), `/simplify` and `/security-review` cover that without installing anything.
- The slow code relies heavily on I/O, network latency, or complex shared objects rather than top-level deterministic functions over plain data (`fast-anything` cannot port those).

## Choose a workflow

| Need | Workflow | Primary tool / pattern |
|---|---|---|
| Understand PR data flow, schemas, and API changes | Step 1: Visual PR recap | `/visual-recap` (`BuilderIO/skills`) |
| Remove noisy comments without breaking fragile workarounds | Step 2: 4-pile comment audit + pointer rule | ADR migration + ratchet prompt |
| Speed up CPU-hot functions safely | Step 3: Profile and port to Rust | `fast-anything` (`EL4CTEO/fast-anything`) |

## Step 1: Review PRs with `/visual-recap`

`visual-recap` compiles a branch, commit, or PR diff into an interactive MDX document (data-model tables, API endpoint contracts, file trees, diagrams, and annotated code) rendered in the open-source Agent-Native plans app (`plan.agent-native.com`). Recaps are hosted by default; for private code use its local-files mode (`AGENT_NATIVE_PLANS_MODE=local-files`, see the skill's `references/local-files.md`).

Before installing, check the official repo or docs and get the user's OK.

1. Install the skill alone, or install it together with the automated PR GitHub Action (`pr-visual-recap.yml`):
   ```bash
   # Skill only
   npx skills add https://github.com/builderio/skills --skill visual-recap

   # Skill + GitHub Action workflow for every PR
   npx @agent-native/skills@latest add --skill visual-recap --with-github-action
   ```
2. Run `/visual-recap` against the target branch or PR diff.
3. Click an item or select text, choose **Agent** (inline fix or side chat) or **Human** (posted as a PR comment), and type the comment. This flow is shown in the source video; the skill README does not document it, so confirm it in your version.
4. Still inspect security-sensitive, auth, and edge-case logic in the raw diff; `/visual-recap` supplements rather than replaces line-level review.

## Step 2: Audit comments without erasing workaround context

Raw comment deletion creates a subtle failure mode: when inline explanations for non-obvious workarounds disappear, future coding-agent runs frequently break those workarounds. Run the audit one module or folder at a time ("ratchet" approach) and preserve one-line pointers.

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
3. If enabling a no-comments lint rule, whitelist the ADR/issue pointer regex so protective one-liners pass CI.

## Step 3: Port only the slow 5% to Rust with `fast-anything`

`fast-anything` profiles your running application, identifies top-level deterministic functions over plain data (numbers, strings, lists, maps), hands each hot function and up to 500 recorded calls to a coding agent to port into a standalone Rust crate, verifies parity, and gates enablement behind benchmarks.

Before installing, check the official repo or docs and get the user's OK.

1. **Install and verify toolchain:** Scanning requires only your app's runtime (Python 3.10+, Node 22+/Bun/Deno, Go 1.22+, PHP 8.1+, Ruby 3.3+, Java 22+, etc.); porting requires Rust (`rustup`).
   ```bash
   npm install -g @el4cteo/fast-anything
   # or: cargo install fast-anything

   fast-anything doctor
   ```
   Optional Claude Code integrations:
   ```bash
   # As a Claude Code plugin
   /plugin marketplace add EL4CTEO/fast-anything
   /plugin install fast-anything@fast-anything

   # Or as an MCP server
   claude mcp add fast-anything -- fast-anything mcp
   ```
2. **Scan first** to inspect candidate functions before modifying code:
   ```bash
   fast-anything scan -- python app.py
   ```
3. **Run the automated port-and-verify loop** (swap in your normal run command):
   ```bash
   fast-anything go --agent claude -- python app.py
   ```
   Or run stages manually: `port [id]` -> `verify` (replays up to 500 recorded calls, with every fifth held back from the agent, plus `NaN`, `±Infinity`, `-0.0`, empty, non-ASCII and larger inputs) -> `bench` -> `enable` / `disable` -> `report`.
4. **Roll back instantly if needed:** Ports that fail parity or run slower per call stay disabled automatically; bypass all enabled ports at runtime with:
   ```bash
   FAST_ANYTHING_DISABLE=1 python app.py
   ```

## Options compared

| Approach | What it is for | When to pick it | Official source |
|---|---|---|---|
| `visual-recap` skill vs raw diff | High-level interactive PR overview | Cross-cutting diffs (schema + API + UI) | [BuilderIO/skills](https://github.com/BuilderIO/skills) |
| `BuilderIO/agent-native` local mode vs hosted | Viewing generated MDX recaps | Local mode when code/diffs cannot leave the machine | [BuilderIO/agent-native](https://github.com/BuilderIO/agent-native) |
| `fast-anything` CLI vs plugin/MCP | Profiling and porting hot functions | CLI (`go`) for scripted runs; plugin/MCP inside interactive Claude sessions | [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) |

## Caveats

- As of 2026-12-06, `visual-recap` does not replace line-by-line security or correctness review; verify auth, validation, and concurrency in the raw diff.
- The comment-deletion anecdote claiming agents broke workarounds in `13/25` runs without comments vs `2/25` with comments could not be traced to a published study; treat the exact numbers as unverified, though keeping one-line ADR/issue pointers is good defensive practice.
- As of 2026-12-06, `fast-anything` does **not** optimize functions inside their original language—it ports them to Rust and calls them via FFI/bindings. Multi-threaded `100x`+ gains (e.g., 116x on Python fuzzy dedupe) represent best-case CPU workloads; author benchmarks on an i5-10500 range down to ~2.7x (C++) and ~3x (Java overall due to JVM startup).

## Credits

- Visual recap PR skill: video by @steve8708 (https://www.instagram.com/reel/DaTDKOGhCTc/); primary repos: [BuilderIO/skills](https://github.com/BuilderIO/skills/tree/main/skills/visual-recap), [BuilderIO/agent-native](https://github.com/BuilderIO/agent-native).
- Comment audit prompt and workaround catch: video by @cristiancruz (https://www.instagram.com/reel/DgXzxZ7o5P0/); primary sources: Matt Pocock on [X](https://x.com/mattpocockuk/status/2123798388227403983) and repost on [AI Engineer Guide](https://aiengineerguide.com/til/matt-pococks-prompt-for-removing-junk-comments/).
- Targeted Rust porting (`fast-anything`): video by @rahuliyer.ai (https://www.instagram.com/reel/DgbwTrQhjeZ/); primary repo: [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything).
