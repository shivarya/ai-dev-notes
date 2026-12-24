---
name: token-budget
description: Measures, monitors, and reduces Claude Code token burn and usage-limit consumption using built-in commands (/usage, /context, /clear), model splitting (/advisor, CLAUDE_CODE_SUBAGENT_MODEL), Code Mode, status bars, and token-saving add-ons (RTK, Graphify, SpannerCG, Ponytail, Headroom, OmniRoute). Use when hitting Claude Code usage limits, asking "why is Claude Code so expensive" or "where did my tokens go", diagnosing bloated sessions, cutting MCP tool overhead or noisy shell output, or configuring a cheaper model split (Sonnet main, Opus advisor, Haiku subagents, opusplan). For saving task state before /clear, see session-handoff.
---

# Claude Code Token Budget

Long Claude Code sessions compound token spend because every turn re-reads prior messages, tool outputs, and loaded tool metadata. This workflow pairs zero-install session hygiene and built-in model routing with targeted compression, codebase-graph, and CLI-filtering tools so usage limits last longer without sacrificing accuracy on hard decisions.

## When to use / when not to

- **Use** when hitting Pro/Max plan limits, seeing high API bills, or noticing slow, bloated sessions.
- **Use** when many MCP servers, verbose shell logs, or blind codebase grepping fill context early.
- **Do not use** for saving and resuming task state across cleared sessions; see `session-handoff`.
- **Do not use** for starter plugins (`claude-code-setup` and the official marketplace) or `CLAUDE.md` authoring; see `coding-agent-bootstrap` and `agent-instructions-authoring`.
- **Do not use** for UI design libraries (`ui-ux-pro-max`, listed in one token-plugin roundup); see `ai-ui-design-polish`.

## Workflow

### Step 1: Measure where tokens go

Run built-in diagnostics inside Claude Code before installing anything:

```text
/context
/usage
```

- `/context` breaks down what is currently occupying the context window against the cap.
- `/usage` (`/cost` is now an alias) shows session cost, plan usage limits and, on subscription plans, a breakdown of what counted against them (as of 2026-12-06).

For persistent visibility, add a status line (`ccstatusline`) or audit local transcripts offline (`claude-token-counter`). Before installing, check the official repo or docs and get the user's OK.

```bash
# Interactive TUI to add model, context %, cost, and timer to Claude Code's status bar
npx -y ccstatusline@latest

# Local-only API-equivalent cost tracker reading ~/.claude/projects/
npx claude-token-counter
```

### Step 2: Apply zero-install session habits

1. **Clear between unrelated tasks:** Run `/clear` instead of dragging finished work into a new task.
2. **Batch related requests:** Combine "summarize, extract issues, suggest fixes" into one prompt instead of three sequential messages.
3. **Plan before editing:** Use plan mode on non-trivial tasks so Claude aligns on the approach before burning tokens on wrong-turn edits.
4. **Pick your model at session start:** Switching models mid-session breaks the prompt cache and triggers cold-cache token spikes.
5. **Trim unused MCP servers:** Run `/mcp` to disable idle servers and prefer lightweight CLIs (such as `gh`) when a full MCP integration is unnecessary.

### Step 3: Split models (Sonnet main + Opus advisor + Haiku subagents)

Route routine coding to Sonnet, reserve Opus for hard architectural or debugging moments via the experimental advisor tool, and send read-only exploration subagents to Haiku:

```text
/model sonnet
/advisor opus
```

Or launch a one-off session with `claude --advisor opus` (disable with `/advisor off`). Selecting `/advisor opus` saves `"advisorModel": "opus"` in user settings.

To default subagents to Haiku, add `CLAUDE_CODE_SUBAGENT_MODEL` to the `env` block in `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_SUBAGENT_MODEL": "haiku"
  }
}
```

- **Override behavior:** A per-invocation model or the subagent definition's own `model:` field (including `inherit`) takes precedence over `CLAUDE_CODE_SUBAGENT_MODEL`. To force one model on every subagent, also set `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (Claude Code v2.1.257+).
- **Pairing constraint:** The advisor must rank at or above the main model (for example, Opus advising Sonnet).
- **Cache note:** Toggling `/advisor` mid-session keeps the main model's prompt cache; switching the main model with `/model` does not.
- **Plan-only alternative:** Use the `opusplan` model alias if you want Opus strictly in plan mode and Sonnet for execution, without mid-task advisor calls.

### Step 4: Cut tool and codebase overhead

Pick only the mechanism that matches your bottleneck:

- **Dozens of tool calls or large intermediate payloads (Code Mode / PTC):** Enable Claude Code's experimental Code Mode so Claude writes JavaScript that makes several tool calls in one step (needs Claude Code v2.1.323+, an interactive terminal session, and Opus 5.5, Sonnet 5.5, Haiku 5.5 or Fable 5.2; a Code Mode session can only be resumed with Code Mode on). For Cloudflare's own API, its Code Mode MCP server (`https://mcp.cloudflare.com/mcp`) exposes just `search()` + `execute()` in about 1,000 tokens:
  ```bash
  CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 claude
  ```
  When building custom agents on the Anthropic API with many tools, enable Programmatic Tool Calling with `code_execution_20260120` and mark tools with `allowed_callers: ["code_execution_20260120"]` (for 3-4 tools, standard calls are simpler).
- **Noisy shell outputs (`RTK`):** Intercepts `Bash` tool calls via a `PreToolUse` hook and strips verbose logs. Before installing, check the official repo or docs and get the user's OK.
  ```bash
  # macOS/Linux: brew install rtk | Windows: winget install rtk-ai.rtk
  # Cargo: install from the repo URL (cargo install --git https://github.com/rtk-ai/rtk),
  # never the unrelated crates.io "rtk"; see the project's install guide
  rtk init -g   # adds a PreToolUse hook for Claude Code; restart Claude Code
  rtk gain      # shows estimated savings
  ```
- **Large unfamiliar repos (`Graphify`):** Builds a tree-sitter knowledge graph (~40 languages; Python 3.11.5-3.14) and installs a `PreToolUse` hook before Glob/Grep. Before installing, check the official repo or docs and get the user's OK.
  ```bash
  uv tool install graphifyy
  graphify install
  ```
  Inside Claude Code, run `/graphify .` to build the graph (`graphify-out/`), then query with `/graphify query "<question>"` or `/graphify path A B` (same verbs on the CLI). Use `graphify install --project` for a per-repo install. Optional git auto-rebuild: `graphify hook install` (`graphify hook status` / `graphify hook uninstall`).
- **Large repos the agent keeps searching (`SpannerCG`, Google Cloud, MIT):** indexes a repo once into a graph of symbols and relationships (calls, imports, extends) and serves it over MCP to Claude Code, Codex or Antigravity. Google reports up to 50% fewer tokens and 65% fewer tool calls in its own A/B tests; independent results are mixed. Needs Node.js 22.16+. Before installing, check the official repo or docs and get the user's OK.
  ```bash
  claude plugin marketplace add cloudspannerecosystem/spannercg
  claude plugin install spannercg@spannercg
  # then ask "Set up SpannerCG" or run /spannercg:spannercg-setup
  ```
  Without a Google Cloud project, run Spanner Omni in Docker (the README's command uses `--network host`; about 4 GB RAM per vCPU), then `spannercg setup --backend omni`, and in the repo `spannercg census` and `spannercg index --store-source`. The README documents this local route for Linux and macOS only. Measure with `/usage` on the same task with and without it.
- **Over-engineered or duplicate code (`Ponytail`):** Prompts Claude to reuse stdlib/existing code before writing new code. Before installing, check the official repo or docs and get the user's OK.
  ```text
  /plugin marketplace add DietrichGebert/ponytail
  /plugin install ponytail@ponytail
  ```
- **Context proxy compression (`Headroom`) or free-tier fallback (`OmniRoute`):** Use Headroom for non-critical sessions with repetitive JSON/logs, and OmniRoute only on non-proprietary code when you need multi-provider fallback after limits run out. Before installing, check the official repo or docs and get the user's OK.
  ```bash
  # Headroom (Apache-2.0)
  uv tool install --python 3.13 "headroom-ai[all]"
  headroom wrap claude   # undo with: headroom unwrap claude

  # OmniRoute (MIT) - local gateway on http://localhost:20128/v1
  npm install -g omniroute
  omniroute configure claude
  ```

## Options compared

| Tool / Method | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| Built-in `/usage` & `/context` | Session token & cap breakdown | Always first, zero install | [Claude Code costs](https://code.claude.com/docs/en/costs) |
| Model split (`/advisor` + Haiku) | Cheaper main/subagent execution | Long coding runs on Anthropic API or Claude plan | [Advisor docs](https://code.claude.com/docs/en/advisor) |
| `ccstatusline` | Persistent terminal status bar | Ongoing context & timer visibility | [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) |
| `claude-token-counter` | Offline per-model cost breakdown | Quick historical check across `~/.claude/projects/` | [maludb/claude-token-counter](https://github.com/maludb/claude-token-counter) |
| Experimental Code Mode / PTC | Batched script execution over tools | Workflows chaining many API/MCP calls | [Code Mode docs](https://code.claude.com/docs/en/code-mode) |
| `RTK` | Filters noisy `Bash` output | Test suites, git diffs, and long CLI logs | [rtk-ai/rtk](https://github.com/rtk-ai/rtk) |
| `Graphify` | Codebase knowledge graph | Onboarding or navigating large multi-file repos | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) |
| `SpannerCG` | Code graph served over MCP from Spanner (or local Spanner Omni) | Very large or multi-repo codebases, or a graph shared by a team | [cloudspannerecosystem/spannercg](https://github.com/cloudspannerecosystem/spannercg) |
| `Ponytail` | Reuse-first coding prompt skill | Cutting verbose boilerplate in new features | [DietrichGebert/ponytail](https://github.com/dietrichgebert/ponytail) |
| `Headroom` | Local proxy compressing history/tool I/O | Log-heavy loops tolerant of lossy compression | [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) |
| `OmniRoute` | Multi-provider fallback gateway | Non-sensitive work when Claude quota hits zero | [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) |

## Caveats

- **MCP deferred loading (as of 2026-11-27):** Claude Code now defers MCP tool definitions via MCP tool search by default; the older claim that every idle MCP server injects ~18,000 tokens per message is outdated, though disabling unused servers still trims names and instructions.
- **Advisor limits (as of 2026-12-06):** Experimental; unavailable on Bedrock, Google Cloud Agent Platform, and Microsoft Foundry. Claude decides when to consult the advisor (no setting caps calls), each advisor call bills on top of the main model, and the video claim of "50% savings" is not an Anthropic figure.
- **Unverified or self-reported savings (as of 2026-11-27):** Ponytail's claimed reductions range from ~4% to 53% depending on baseline and model; RTK (`bytes/4` estimates, `Bash` only—does not filter `Read`/`Grep`/`Glob`), Headroom, and Code Mode workflow percentages vary widely by workload.
- **Stale pricing & tiny repo (as of 2026-11-27):** `claude-token-counter` (6 stars, no commits since 2026-06-15) matches models by family name only, overstating Fable 5.2, Opus 5.5, Sonnet 5/5.5, and Haiku 5.5 costs.
- **Security & privacy risks:** Never route proprietary code through `OmniRoute` without checking each provider's data-retention policy; its "1.6B/11.3B free tokens" headline is aggregate marketing math (~90M real per its own README). For `RTK`, avoid the unrelated `rtk` crate on crates.io.
- **Incomplete source list:** Hacks 8-9 of tier 1 and full tier 2-3 items from `@nateherkai`'s YouTube video were not published in the saved clip; only items confirmed in primary docs or public summaries are included above.

## Credits

- Tier-one Claude Code token habits: video by `@nateherkai` (https://www.instagram.com/reel/DW1gLxPCGUW/); docs: https://code.claude.com/docs/en/costs
- Graphify codebase knowledge graph: video by `@codenameposhan` (https://www.instagram.com/reel/DZbuFiNMvyh/); repo: https://github.com/Graphify-Labs/graphify
- claude-token-counter cost check: video by `@edhonour` (https://www.instagram.com/reel/DZvsN_3pUis/); repo: https://github.com/maludb/claude-token-counter
- Ponytail Opus vs Haiku benchmarks: video by `@chase.h.ai` (https://www.instagram.com/reel/DZyKQedpGTA/) and `@techie007.dev` (https://www.instagram.com/reel/DatPOdiTLTA/); repo: https://github.com/dietrichgebert/ponytail
- Five Claude Code add-ons (OmniRoute, Headroom): video by `@nick_saraev` (https://www.instagram.com/reel/Dbn6ElTvw_W/); repos: https://github.com/cheaper-inference/OmniRoute, https://github.com/headroomlabs-ai/headroom
- Three token/gateway add-ons: video by `@techie007.dev` (https://www.instagram.com/reel/DbqtluAynxH/)
- Four token-saving plugins (Ponytail, Graphify, RTK): video by `@nathanhodgson.ai` (https://www.instagram.com/reel/DfuzWxQEg1d/); repo: https://github.com/rtk-ai/rtk
- Code Mode & Programmatic Tool Calling: videos by `@duncanrogoff` (https://www.instagram.com/reel/Df9VMkRiml0/), `@rollins.io` (https://www.instagram.com/reel/DfChx__IAFC/), and `@virex.explains` (https://www.instagram.com/reel/DgAofynuows/); docs: https://code.claude.com/docs/en/code-mode, https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling, https://blog.cloudflare.com/code-mode-mcp/
- Model split (Sonnet + Opus advisor + Haiku subagents): video by `@studyingwithjake` (https://www.instagram.com/reel/Dgis35ShrZf/); docs: https://code.claude.com/docs/en/advisor, https://code.claude.com/docs/en/model-config
- SpannerCG code graph over MCP: video by `@moresaraev` (https://www.instagram.com/reel/DhQhY-iIaCD/); repo: https://github.com/cloudspannerecosystem/spannercg; post: https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner
- Claude Code status bar (`ccstatusline`): video by `@brand.nat` (https://www.instagram.com/reel/DWgjvcFEiF4/); repo: https://github.com/sirmalloc/ccstatusline
