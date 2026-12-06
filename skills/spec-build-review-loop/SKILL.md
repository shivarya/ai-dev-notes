---
name: spec-build-review-loop
description: Sets up a self-fixing spec, build and review loop (three project skills) and script-checkable parity verification for coding agents. Use when starting a non-trivial feature to stop prompt-by-prompt iteration, when the user says "interview me before coding" or "keep fixing until it matches the spec", forcing an agent to interview for a spec before coding, looping implementation against an acceptance checklist until clean, or verifying a legacy code migration with Anthropic's code-modernization plugin, differential output comparison, adversarial edge cases, and canary fault checks. For reviewing an existing PR, see pr-review-and-comments; for parallel agents, see multi-agent-worktrees.
---

# Spec-Build-Review Loops and Parity Verification

Prompting an agent piece by piece invites scope creep, missed requirements, and "looks good to me" regressions. Replace ad-hoc iteration with a structured `/spec` → `/build` → `/spec-review` loop for new builds, and add script-checkable parity verification (differential runs, generated edge cases, and canary breaks) when migrating legacy code.

## When to use / when not to

**Use when:**
- Starting a non-trivial feature where vague prompts lead to rework or invented requirements.
- You want an agent to grade its own build against a concrete spec and fix gaps before handing work back.
- Migrating or rewriting legacy code where passing happy-path unit tests hides edge-case divergence.

**Do not use when:**
- Reviewing an already-open PR or auditing inline comments (`pr-review-and-comments`), or porting hot functions to Rust (`rust-hot-path-port`).
- Writing root `CLAUDE.md` / `AGENTS.md` behavioral rules—see `agent-instructions-authoring`.
- Coordinating multiple parallel agents in separate Git branches—see `multi-agent-worktrees`.
- Handing off long-running session state before `/clear`—see `session-handoff`.

## Steps and decision rules

### Workflow A: The `/spec` → `/build` → `/spec-review` loop (new features)

Separate planning, execution, and grading into three project skills (for example `.claude/skills/spec/`, `.claude/skills/build/`, and `.claude/skills/spec-review/`). Do not name the grader `review`: Claude Code already has a built-in `/review` (an alias of `/code-review`), and `/verify` is also a bundled skill. The source video calls the third skill `/review`.

1. **`/spec` — Interview first, write zero code:**
   Have the agent ask one question at a time until goal, must-haves, non-goals, constraints, edge cases, and a checkable definition of done are unambiguous, then save `specs/<feature>.md`:
   ```markdown
   Interview me one question at a time about this feature until you know the exact goal,
   inputs/outputs, constraints, non-goals, edge cases, and checkable definition of done.
   Do not write any application code. When everything is clear, write the spec to
   specs/<feature>.md with numbered requirements (REQ-1, REQ-2, ...) and concrete verification checks.
   ```

2. **`/build` — Implement strictly to the spec:**
   Constrain the builder so it cannot invent features or refactor unrelated files:
   ```markdown
   Read specs/<feature>.md and implement every numbered requirement exactly as written.
   Do not add unrequested features, abstractions, or unrelated refactors.
   When finished, output a requirement-by-requirement coverage table mapping each REQ-N
   to the exact files and tests that implement it.
   ```

3. **`/spec-review` — Grade against the spec and loop:**
   Force evidence-based comparison against `specs/<feature>.md` rather than subjective praise:
   ```markdown
   Compare the current implementation against specs/<feature>.md requirement by requirement.
   Run the project's test/typecheck/build commands and inspect actual outputs.
   For every unmet requirement, bug, or missing edge case, cite the exact REQ-N and file/line,
   and list the concrete fixes needed. Only output PASS when 100% of requirements and checks pass.
   ```

4. **Run the loop:** Execute `/spec` first, review `specs/<feature>.md`, then instruct Claude Code (the source page recommends a high effort level, set with `/model` or `/effort`):
   ```text
   Loop /build and /spec-review against specs/<feature>.md until /spec-review reports PASS with zero open gaps.
   ```

**Zero-install alternative (rubric self-critique):** For one-off documents, specs, or small modules without creating skills, add this instruction at the end of a prompt:
```text
Write a 0-100 scoring rubric for this task, grade your draft strictly against each criterion,
rewrite the weakest parts, and repeat until the score stops improving. Show the final score breakdown.
```

### Workflow B: Legacy migration & parity verification (`code-modernization`)

When rewriting or migrating an existing system, passing model-authored unit tests does not prove behavioral equivalence. Use Anthropic's official `code-modernization` plugin—or apply its four verification rules manually.

Before installing, check the official repo or docs and get the user's OK.

1. **Install the official plugin:**
   ```text
   /plugin install code-modernization@claude-plugins-official
   ```
   Or from the shell:
   ```bash
   claude plugin install code-modernization@claude-plugins-official
   ```

2. **Start in a separate work folder** (nothing edits the legacy source; commands write to `analysis/<name>/` and `modernized/`). `modernize` asks what you want and prints the first command; or go step by step:
   ```text
   /code-modernization:modernize
   /code-modernization:modernize-preflight <name> --source <path to your code>
   /code-modernization:modernize-status <name>
   ```
   The path continues with `modernize-assess`, `modernize-map`, `modernize-extract-rules` (+ `modernize-review` by a person), `modernize-brief` (the plan you approve before anything is built), one build route (`modernize-uplift`, `modernize-transform` or `modernize-reimagine`), `modernize-verify` (the proof) and `modernize-harden` (security scan). Pilot on one module first: some steps start many agents.

3. **Enforce the four script-checkable proof rules** (inside `modernize-verify` or in any custom migration):
   - **Differential byte comparison:** Run both legacy and modernized code on identical inputs and diff outputs byte-for-byte with a script. Mask only fields that *must* vary (timestamps, generated IDs), declare explicit tolerances for floats, and log every masked field.
   - **Adversarial edge-case generation:** Generate at least 10 new inputs not seen in existing tests—boundary values, empty payloads, oversized records, unusual ordering, and malformed inputs—and diff both systems again. Decide upfront whether legacy quirks should be preserved verbatim.
   - **Canary fault check:** Deliberately break one line of business logic and verify the test suite turns red; also mutate one byte of an output to prove the comparison script catches mismatches.
   - **Clean-session re-verification:** Run `modernize-verify` in a fresh session, delete previous build artifacts, re-run the full suite, and read pass/fail counts from the test runner's own report files (a run with zero executed tests or all skipped tests counts as a failure).

## Options compared

| Approach | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| `/spec` + `/build` + `/spec-review` skills | Structured feature loop against `specs/<name>.md` | Multi-step features where prompt-by-prompt steering causes drift | [build-a-loop overview](https://ai-basic-series.vercel.app/build-a-loop) |
| 0–100 rubric self-critique | Inline iterative refinement with no setup | Single-turn tasks (specs, copy, isolated utilities) | [build-a-loop overview](https://ai-basic-series.vercel.app/build-a-loop) |
| `code-modernization` plugin | Phased legacy analysis, rewrite, and `modernize-verify` parity proof | Rewrites/migrations where the legacy binary or script can still execute | [claude-plugins-official](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-modernization) |

## Caveats

- **Unpublished prompt text (as of 2026-12-06):** The original creator's verbatim `/spec`, `/build`, and `/review` prompts sit behind an email gate on a marketing funnel page; the templates above are clean implementations of the documented workflow.
- **Third-party installer on funnel page:** The `build-a-loop` page also promotes a terminal script that downloads a zip for a `"plan-optimizer"` skill—inspect any downloaded archive before executing it.
- **Unverified claims:** Claims that Andrej Karpathy or Boris Cherny use this exact 3-skill setup are the video creator's framing without a primary citation.
- **Plugin telemetry (as of 2026-12-06):** `code-modernization` sends whole-number usage counts through Claude Code's own telemetry (off when Claude Code telemetry is off); see its README.
- **Verification scope (as of 2026-12-06):** The `code-modernization` walkthrough reflects the plugin README rather than an independent large-codebase benchmark; byte-for-byte parity checks require an executable legacy baseline and still need human review for security and stateful side effects.

## Credits

- `/spec`, `/build`, `/review` loop: video by @cooper.simson (https://www.instagram.com/reel/DZebMX1vZx6/); summary page: [ai-basic-series.vercel.app/build-a-loop](https://ai-basic-series.vercel.app/build-a-loop).
- `code-modernization` parity verification: video by @therobertta (https://www.instagram.com/reel/Dfu0Zi7JVAS/); official plugin: [anthropics/claude-plugins-official (`code-modernization`)](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-modernization).
