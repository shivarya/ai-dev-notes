---
name: multi-agent-worktrees
description: Orchestrates parallel coding agents with Git worktree isolation, shared task boards, single-agent playbooks, and multi-agent harnesses. Use when the user wants several agents working at once, asks how to run Claude in parallel without edit collisions, is splitting a large coding task across parallel agents, setting up Claude Code --worktree sessions or subagents with worktree isolation, running overnight orchestrators (gnhf, treehouse, no-mistakes, firstmate), testing visual or swarm harnesses (Munder Difflin, Ruflo), or choosing between single-agent playbooks and multi-agent setups. For a single-agent spec/build/review loop, see spec-build-review-loop; for session handoffs, see session-handoff.
---

# Multi-Agent Worktrees and Orchestration

Running multiple coding agents in the same checkout causes edit collisions, stale context, and silent regressions. Isolate parallel workers in dedicated Git worktrees synchronized by a shared task board—or, when a workflow is repetitive rather than genuinely parallel, replace fragile multi-agent chains with one agent running versioned playbooks.

## When to use / when not to

**Use when:**
- A large feature, refactor, or migration splits cleanly into independent modules that can run in parallel.
- Setting up Claude Code worktrees (`--worktree` / `isolation: worktree`) with a lead-and-helpers harness.
- Evaluating dedicated multi-agent tools (`firstmate`, `treehouse`, `gnhf`, `no-mistakes`, `munder-difflin`, `ruflo`) or cloud-backed shared workspaces.
- Deciding whether to build many specialized agents or one agent with playbooks and a verifiable definition of done.

**Do not use when:**
- You need a single-stream `/spec` → `/build` → `/review` loop—see `spec-build-review-loop`.
- You are trimming `CLAUDE.md` / `AGENTS.md` instructions or setting verifier gates—see `agent-instructions-authoring`.
- You are managing context handoffs between sessions—see `session-handoff`.
- You are optimizing token costs or `/advisor` model routing—see `token-budget`.

## Steps and decision rules

### 1. Decide: one agent + playbooks vs. parallel agents

Before spawning multiple agents, check whether the job is **parallelizable** or merely **repeatable**:

- **Repeatable workflow (one agent + playbooks):** Use Cooper Simson's *AI Delegation Loop* instead of wiring separate brittle agents together. Build one folder per recurring job with four parts:
  1. **Interview:** Have the agent interview you step by step until it captures your exact judgment.
  2. **Playbook (`SKILL.md`):** Turn the interview into a repeatable procedure. Fix the playbook—never just the chat—when output misses.
  3. **Toolbox:** Store approved scripts, templates, and reference files in the job folder and link them from `SKILL.md` so the agent reuses them instead of regenerating from scratch.
  4. **Proof (Definition of Done):** Require 5–10 objective, evidence-backed checks (file paths, counts, loaded URLs, rendered screenshots, passing tests—never vague words like "clear" or "professional"). Require the agent to run every check, fix failures, report one-line pass/fail evidence per check, and stop to diagnose the process if more than two checks fail on the first pass.

- **Independent parallel workstreams (lead + worktrees):** Proceed to Step 2 when multiple files or subsystems can advance concurrently without blocking each other.

### 2. Run the lead + worktree helpers pattern in Claude Code

Coordinate parallel agents through **shared state on disk** rather than chat history so workers do not drift:

1. **Create a single source-of-truth task board** (for example `TASKS.md` at the repo root) listing task ID, scope/files, owner, status (`todo` | `in-progress` | `review` | `done`), and branch name.
2. **Start isolated worktrees** (requires a Git repo with at least one commit):
   ```bash
   # Launch a named isolated Claude Code session (.claude/worktrees/<name>/ on branch worktree-<name>)
   claude --worktree feature-auth
   # Short flag; omit the name and Claude generates one
   claude -w
   ```
   - Add `.claude/worktrees/` to `.gitignore`. Run `claude` once in the repo first to accept workspace trust.
   - Each worktree is a fresh checkout: install dependencies there before helpers start.
   - For subagents spawned inside a session, set `isolation: worktree` in the subagent definition (or ask Claude to "use worktrees for your agents") so each helper gets its own checkout and edits to the main checkout are blocked.
   - Add a `.worktreeinclude` file (`.gitignore` syntax) at the repo root so gitignored files like `.env` are copied into new worktrees. Gitignored files are not counted as work at exit, so copy out anything you need before removing a worktree.
   - Control the starting commit with the `worktree.baseRef` setting: `"fresh"` (default, the remote default branch) or `"head"` (your local `HEAD`, needed when helpers must build on unpushed work).
   - For a one-shot mechanical change across many files, the bundled `/batch <instruction>` skill plans 5-30 units and runs one background subagent per unit in its own worktree.
3. **Run the loop:** The lead agent (in the main checkout) decomposes work and writes `TASKS.md`; each helper gets one task ID, implements and tests it in its own worktree branch, and reports status back. Only the lead edits `TASKS.md`: each worktree has its own copy of tracked files, and isolated helpers are blocked from editing the main checkout. The lead reviews, merges finished branches, updates the board, and re-plans.

### 3. Add specialized open-source tooling (optional)

Before installing, check the official repo or docs and get the user's OK.

**Kun Chen's open-source agentic workflow tools (`github.com/kunchenguid`):**

- **`treehouse`** — manages a pool of Git worktrees for parallel tasks:
  ```bash
  # macOS / Linux
  curl -fsSL https://kunchenguid.github.io/treehouse/install.sh | sh
  # Windows (PowerShell)
  irm https://kunchenguid.github.io/treehouse/install.ps1 | iex
  # Or via Go
  go install github.com/kunchenguid/treehouse/v3@latest
  ```
- **`gnhf`** — long-running / overnight orchestrator (fresh context per step, failed-attempt rollback, token budgets); run it in a git repo with a clean working tree:
  ```bash
  npm install -g gnhf
  ```
- **`no-mistakes`** — pre-push validation gate (rebase, review, E2E tests, lint fixes, PR creation, CI watch):
  ```bash
  # macOS / Linux
  curl -fsSL https://raw.githubusercontent.com/kunchenguid/no-mistakes/main/docs/install.sh | sh
  # Windows, Go and Nix installs: see the project's installation guide
  # Then, inside a repo (also installs a /no-mistakes skill for your agents):
  no-mistakes init
  ```
- **`firstmate`** — agent distro (`AGENTS.md`, skills, helper scripts) where one primary liaison manages a crew of background agents:
  ```bash
  git clone https://github.com/kunchenguid/firstmate.git
  ```
- **`lavish-axi`** — renders agent-written HTML plans/reports locally for highlighted annotation and polling (`npx -y lavish-axi <file.html>`, or install its skill via `npx skills add kunchenguid/lavish-axi --skill lavish`).

**Visual desktop office (`HarnessMD/munder-difflin`):**

Runs Claude Code, Codex, Gemini CLI, OpenCode, and other CLIs as characters in a local Electron office with an orchestrator, mailboxes, and `node-pty` terminals. Releases ship as **source code only** (requires Node 22 or Node 20—not Node 26—plus a C/C++ toolchain for `node-pty`):
```bash
git clone https://github.com/HarnessMD/munder-difflin.git
cd munder-difflin
npm install
npm run dev    # or npm run dist to package
```

**Cloud-mounted shared workspace (for cloud sandboxes & large binaries):**

Git worktrees break down when ephemeral cloud sandboxes or multi-gigabyte binary assets (like video) must be visible live without `git push`/`pull`. The architectural pattern (used by Compound on Cloudflare) pairs one **Durable Object + SQLite** per workspace for metadata/state with **R2** object storage for file bytes, streaming only requested ranges so sandboxes stay disposable. Public Cloudflare building blocks for this pattern are `@cloudflare/computer` and **Cloudflare Artifacts**.

**Swarm framework (`ruvnet/ruflo`, formerly `claude-flow`):**

Orchestrates large agent swarms with hooks, shared memory, and MCP tools (inspect source and run only inside an isolated sandbox):
```bash
npx ruflo@latest init
# Or MCP-only without project scaffolding:
npx -y ruflo@latest mcp start
```

## Options compared

| Option | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| Claude Code `--worktree` + `TASKS.md` | Native filesystem isolation + shared task board | Default choice for 2–8 parallel tasks in one Git repo | [Claude Code worktrees](https://code.claude.com/docs/en/worktrees) |
| One agent + Playbooks | `SKILL.md` + toolbox folder + verifiable Proof checklist | Repeatable single-stream jobs where multi-agent chains are brittle | [Actionable AI guides](https://theactionableai.com) |
| `treehouse` / `gnhf` / `no-mistakes` / `firstmate` | Modular CLI worktree pool, overnight runner, push gate, crew distro | Power users running 5–10 unattended tasks with automated E2E gates | [kunchenguid/firstmate](https://github.com/kunchenguid/firstmate) |
| Munder Difflin | Local Electron pixel-office GUI over agent CLIs | Visual monitoring of multi-CLI teams with mailboxes | [HarnessMD/munder-difflin](https://github.com/HarnessMD/munder-difflin) |
| Shared cloud FS pattern | Durable Object + R2 mounted workspace | Ephemeral cloud sandboxes or large non-Git binary files | [Cloudflare Computer blog](https://blog.cloudflare.com/cloudflare-computer/) |
| Ruflo (`claude-flow`) | Full swarm framework with memory and MCP orchestration | Experimental swarm sandboxes only (after security audit) | [ruvnet/ruflo](https://github.com/ruvnet/ruflo) |

## Caveats

- **Token multiplication (as of 2026-12-06):** Running *N* parallel agents multiplies token burn and subscription rate-limit consumption; start with 2–3 worktrees on a scoped task before scaling.
- **Ruflo (`claude-flow`) security and marketing claims (as of 2026-11-27):** Claims of "75% lower API costs" and "2.5x subscription power" are unverified marketing. Automated registries (Socket, Snyk/Tessl) flagged medium-to-high prompt-injection and command-execution risks in some swarm skills, and GitHub issue #1375 reported leftover processes/directories after uninstall. Run only in a throwaway sandbox after reading the code.
- **Unverified or unavailable items:** A Mac-only one-shot install script linked from a Kun Chen walkthrough video had broken links and remains unverified; the claim that "Anthropic engineers" use the specific AI Delegation Loop setup has no primary source; Compound's own cloud file system has no public repo or product page (as of 2026-12-06).
- **Large-harness benchmarks (as of 2026-11-27):** Anthropic's launch page confirms 1,000 Fable 5.2 agents formalized Fermat's Last Theorem in ~30 hours (vs. 11 days earlier), while the exact "28.7 hours / five tables" details come from secondary reporting.

## Credits

- Kun Chen's multi-agent setup: video by @aiwithsupreet (https://www.instagram.com/reel/DaRvSsoNs6D/); primary repos: [kunchenguid/firstmate](https://github.com/kunchenguid/firstmate), [treehouse](https://github.com/kunchenguid/treehouse), [gnhf](https://github.com/kunchenguid/gnhf), [no-mistakes](https://github.com/kunchenguid/no-mistakes), [lavish-axi](https://github.com/kunchenguid/lavish-axi); overview: [ByteByteGo](https://blog.bytebytego.com/p/an-ex-meta-l8s-agentic-engineering).
- Munder Difflin virtual office: video by @codvyn (https://www.instagram.com/reel/DcI6dgsKe0L/); repo: [HarnessMD/munder-difflin](https://github.com/HarnessMD/munder-difflin).
- One agent plus playbooks (AI Delegation Loop): video by @cooper.simson (https://www.instagram.com/reel/DdVargvpEQ8/); guides: [theactionableai.com](https://theactionableai.com).
- Shared cloud file system for agents: video by @isaacdyor (https://www.instagram.com/reel/DeOcMJfmRfd/); Cloudflare building blocks: [`@cloudflare/computer`](https://blog.cloudflare.com/cloudflare-computer/), [Artifacts](https://blog.cloudflare.com/artifacts-git-for-agents-beta/).
- Lead-agent + worktrees harness pattern: video by @morenicksaraev (https://www.instagram.com/reel/Df651WlBQ20/); docs: [Claude Code worktrees](https://code.claude.com/docs/en/worktrees), [Anthropic long-running harnesses](https://anthropic.com/engineering/effective-harnesses-for-long-running-agents), [Claude Fable 5.2](https://anthropic.com/claude-fable-and-mythos-5-2).
- Claude-Flow / Ruflo: videos by @thevibefounder (https://www.instagram.com/reel/DVRGrHmEmXi/) and @techie007.dev (https://www.instagram.com/reel/DXz7mveTfiP/); repo: [ruvnet/ruflo](https://github.com/ruvnet/ruflo).
