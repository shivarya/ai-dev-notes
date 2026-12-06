---
name: session-handoff
description: Resets degraded Claude Code sessions cleanly with a six-part HANDOFF.md file plus /clear instead of a lossy /compact, and reduces context-switching attention residue while Claude works. Use when a long Claude Code session keeps repeating the same wrong assumptions or bugs, before running /compact or /clear, when handing work off to a fresh session or next day, when the user says "Claude keeps making the same mistake" or "start fresh but keep the progress", or when juggling multiple agent threads and long waits. For token and usage-limit tuning, see token-budget; for parallel agents in worktrees, see multi-agent-worktrees.
---

# Manage Context Resets, Handoff Files, and Session Focus

Prevent context rot and wasted human attention in long Claude Code sessions. Instead of letting `/compact` carry stale assumptions forward—or scattering focus across half a dozen parallel terminal tabs—capture state in a six-part `HANDOFF.md` file before `/clear`, and keep your workflow anchored to one main thread.

## When to use / when not to

**Use when:**
- A long Claude Code session has degraded or keeps reviving an already-failed bug fix.
- Deciding between `/compact`, `/compact <instructions>`, and `/clear` mid-task or between tasks.
- Handing unfinished work across sessions, to a different coding agent, or to tomorrow.
- Feeling scattered while waiting on slow Claude runs across multiple threads.

**Do not use when:**
- Tracking context percentages, `/usage` limits, or MCP token overhead—see `token-budget`.
- Coordinating multiple autonomous agents across git worktrees—see `multi-agent-worktrees`.

## Steps and decision rules

### 1. Choose `/clear` + handoff vs. `/compact`

| Situation | Action | Why |
|---|---|---|
| Switching to an unrelated task | Run `/clear` | Starts a fresh context window; reloads `CLAUDE.md` and Auto Memory; old chat stays on disk (`/resume`) |
| Same task, context healthy, just trimming tool output | `/compact <focus instructions>` | Keeps momentum while specifying what to retain (e.g., `/compact keep the API changes and test commands`) |
| Long session repeating bugs or wrong assumptions | **Write `HANDOFF.md` -> verify -> `/clear` -> resume** | `/compact` can preserve the same faulty assumptions in its summary; a handoff file + clean slate breaks the loop |

### 2. Run the six-part handoff and `/clear` workflow

1. **Generate the handoff file** before resetting (the creator's exact prompt is comment-gated and not published; ask Claude to write `HANDOFF.md` in the repo root with these six sections):

```text
Write HANDOFF.md in the repo root with six sections:
1. Goal: what we are trying to accomplish
2. Current status: where things stand right now
3. Files involved: key paths and symbols
4. What changed: edits already made
5. Failed approaches (DO NOT REPEAT): what failed and why
6. Next step: the exact immediate action to take next
```

2. **Review `HANDOFF.md` before running `/clear`**: verify that dead-end attempts are explicitly listed under **Failed approaches (DO NOT REPEAT)** so the next session does not retry them.
3. **Clear the session**:

```text
/clear
```

*(Need the old transcript back later? Use `/resume`, or `claude --continue` / `claude --resume` from the shell.)*

4. **Resume from the file** in the clean context window:

```text
Read HANDOFF.md, check the current files, and continue from the next step.
```

Always include *"check the current files"*—a handoff file can lag behind reality, and the code on disk remains the source of truth. Delete or archive `HANDOFF.md` once the task ships.

### 3. Cut attention residue while Claude works

Switching to deep unrelated tasks during agent runs leaves "attention residue" (Sophie Leroy, 2009). Pick one of three modes, in order of focus protection:

1. **Toggle fast mode at session start** when speed keeps you on one task:
   - Run `/fast` (or `Option+O` on macOS / `Alt+O` on Windows/Linux) at the *start* of a session.
   - Same model and quality, up to 2.5x faster at a higher price (as of 2026-12-06, supported on Opus 5.5, Opus 5 and Fable 5.2); on the Anthropic API it stays on across sessions until toggled off. See the cost caveat below before turning it on.
2. **Use one "chief of staff" main thread**:
   - Converse only with one persistent lead session (optionally in fast mode) and have it spawn background agents/subagents (`Ctrl+B` to background, `/tasks` to inspect).
   - Batch-review finished background work at set checkpoints instead of context-switching on every completion.
3. **Fill waits with low-cognitive tasks**:
   - If you must wait without fast mode, do rote admin or physical movement (a walk or exercise)—not deep reading or another complex coding thread.

## Caveats

- **Fast mode pricing and cache penalty (as of 2026-12-06)**: fast mode costs more per token (Opus 5.5: $8/$40 per million input/output tokens) and, on Pro/Max/Ultra/Team/Enterprise plans, is paid only from usage credits, not your plan's included usage. Turning it on mid-conversation bills the whole context once at the uncached fast-mode input price, and fast and standard speed keep separate caches. Team/Enterprise Owners must enable it first; it is not available on Bedrock or Microsoft Foundry. Source: https://code.claude.com/docs/en/fast-mode
- **Unverified creator claims**: one source video claims attention residue always lasts "20 minutes" (20–30% mind share) and that a Claude system prompt warns the model the user is exhausted from context switching. Leroy's 2009 paper establishes the attention-residue effect, not those exact numbers, and the system-prompt claim is unverified.
- **Prompt status**: `@buildbizwithai`'s exact gated handoff prompt is not published; the six-part structure and resume instruction above are taken directly from the creator's caption and verified against Claude Code docs (`/clear`, `/compact`, `/resume`).

## Credits

- Six-part handoff file then `/clear`: video by `@buildbizwithai` (https://www.instagram.com/reel/DgZl_shIe3K/); docs: [Claude Code Commands](https://code.claude.com/docs/en/commands), [Claude Code Best Practices](https://code.claude.com/docs/en/best-practices)
- Staying focused while Claude works (fast mode, chief-of-staff thread, waits): video by `@nick_saraev_unfiltered` (https://www.instagram.com/reel/DfsnucxTM5k/); research: Sophie Leroy (2009), *"Why is it so hard to do my work? The challenge of attention residue when switching between work tasks"*, OBHDP 109(2) ([IDEAS/RePEc](https://ideas.repec.org/a/eee/jobhdp/v109y2009i2p168-181.html)); docs: [Claude Code Commands](https://code.claude.com/docs/en/commands), [Fast mode](https://code.claude.com/docs/en/fast-mode)
