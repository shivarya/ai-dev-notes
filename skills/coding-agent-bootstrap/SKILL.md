---
name: coding-agent-bootstrap
description: Bootstraps a new Claude Code environment with starter plugins from Anthropic's official marketplace, agent skill packs, MCP servers, developer CLIs and .claude folder kits. Use when setting up Claude Code for the first time or on a new machine, initializing a repository's .claude configuration, asking "which plugins should I install", adding day-one plugins (superpowers, context7, code-simplifier, feature-dev, pr-review-toolkit, hookify, commit-commands, ralph-loop), wiring Playwright, Firecrawl or sequential thinking, or choosing between starter kits like dotclaude and GSD Core. For finding and vetting other community skills, see skill-discovery-vetting; for writing CLAUDE.md, see agent-instructions-authoring.
---

# Bootstrap Claude Code with Starter Plugins, Skills, and CLIs

Set up a productive Claude Code workspace from scratch without bloating context or installing unvetted repos blindly. Follow a staged path—project scan, core workflow plugins, optional document/design/marketing skills, and service CLIs—so you start with verified official defaults and add specialized tools only when a task calls for them.

## When to use / when not to

**Use when:**
- Setting up Claude Code on a new machine or initializing `.claude/` in a new repository.
- Picking day-one plugins from Anthropic's official marketplace (`claude-plugins-official`) or `anthropics/skills`.
- Choosing between a `.claude` starter kit (`dotclaude`) and a phased orchestration framework (`GSD Core`).
- Connecting browser automation, live library docs, web scraping, or sequential reasoning.

**Do not use when:**
- Searching for or auditing unfamiliar community skills—see `skill-discovery-vetting`.
- Writing or trimming project instructions in `CLAUDE.md` (including what `/init` generates)—see `agent-instructions-authoring`.
- Tuning model tiers, `/usage`, or MCP token overhead—see `token-budget`.

## Steps

Before installing, check the official repo or docs and get the user's OK.

### 1. Scan the repo before adding automation

Install Anthropic's read-only recommender first so you only add hooks, skills, and MCP servers that fit the stack:

```text
/plugin install claude-code-setup@claude-plugins-official
```

Run `/plugin` inside Claude Code to browse registered marketplaces interactively under **Discover**.

### 2. Install the core engineering plugins

Install the baseline set from `claude-plugins-official` (registered by default in Claude Code):

```text
/plugin install superpowers@claude-plugins-official
/plugin install context7@claude-plugins-official
/plugin install code-simplifier@claude-plugins-official
/plugin install feature-dev@claude-plugins-official
/plugin install pr-review-toolkit@claude-plugins-official
/plugin install commit-commands@claude-plugins-official
/plugin install hookify@claude-plugins-official
/plugin install skill-creator@claude-plugins-official
```

- Start with `superpowers` (spec/design/test discipline), `context7` (hosted Upstash remote docs MCP at `mcp.context7.com`), and `code-simplifier` (counteracts over-engineering).
- Add `ralph-loop@claude-plugins-official` when you want iterative verification loops; always cap iterations:

```text
/ralph-loop "<task prompt>" --max-iterations 10 --completion-promise "DONE"
/cancel-ralph
```

### 3. Add optional official skill packs (documents, design, diagrams)

For Word/PDF/Excel/PowerPoint generation or visual design taste, add Anthropic's `anthropics/skills` marketplace or install a single skill via `npx skills`:

```text
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

Or install individual skills via the `skills` CLI (`frontend-design` and `skill-creator` are also in `claude-plugins-official`):

```bash
npx skills add anthropics/skills --skill frontend-design
```

For Excalidraw architecture diagrams (`coleam00/excalidraw-diagram-skill`, PNG export uses Python + `uv`):

```bash
npx skills add coleam00/excalidraw-diagram-skill
```

### 4. Add domain kits or an orchestration harness (pick at most one kit)

- **`.claude` starter kit (`dotclaude`)**: inspects your stack and copies approved agents, rules, safety hooks, and skills after proposing a plan:

```text
/plugin marketplace add poshan0126/dotclaude
/plugin install setupdotclaude@dotclaude
/setupdotclaude
```

Restart Claude Code after `/setupdotclaude` finishes.
- **Phased project harness (`GSD Core`)**: interactive installer for spec-driven multi-phase builds:

```bash
npx @opengsd/gsd-core@latest
```

Then run `/gsd-new-project` (new repo) or `/gsd-onboard` (existing repo).
- **Marketing/CRO/SEO skills** (`coreyhaines31/marketingskills`):

```text
/plugin marketplace add coreyhaines31/marketingskills
/plugin install marketing-skills@marketingskills
```

### 5. Wire CLIs and MCP servers for external services

Prefer lightweight CLIs over heavy MCP servers when a CLI exists; MCP tools in Claude Code are deferred by default, but CLIs stay simpler to inspect:

- **Playwright CLI** (token-efficient browser daemon) or **Playwright plugin** (Microsoft MCP):
  ```bash
  npm install -g @playwright/cli@latest
  playwright-cli install --skills
  ```
  Or in Claude Code: `/plugin install playwright@claude-plugins-official`.
- **Firecrawl** (AI-ready web scraping):
  `/plugin install firecrawl@claude-plugins-official`, or CLI `npm install -g firecrawl-cli`.
- **Sequential thinking MCP** (stdio server):
  ```bash
  claude mcp add --transport stdio sequential-thinking -- npx -y @modelcontextprotocol/server-sequential-thinking
  claude mcp list
  ```
  On Windows, wrap `npx` with `cmd /c` if stdio spawn fails.
- **Service CLIs**: install GitHub CLI (`gh`), Vercel CLI (`npm i -g vercel`), and Supabase CLI (`npm install supabase --save-dev` or OS package manager) so Claude can deploy, manage PRs, and run migrations from the shell.
- **NotebookLM** (`teng-lin/notebooklm-py`, unofficial; drives your Google login): `uv tool install "notebooklm-py[browser]"` (or `pip install` inside a virtualenv), `notebooklm login` (first run downloads Chromium), then `notebooklm skill install` (or `npx skills add teng-lin/notebooklm-py`).
- **Obsidian vaults**: launch `claude` directly inside the vault folder to query and edit markdown notes.

## Options compared

| Option | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| `claude-plugins-official` | Anthropic-vetted plugins & remote MCPs | Default first stop for safe, maintained plugins | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) |
| `anthropics/skills` | `document-skills` & `example-skills` | Office files (docx/pdf/xlsx/pptx), `frontend-design`, `canvas-design` | [anthropics/skills](https://github.com/anthropics/skills) |
| `dotclaude` | `.claude/` kit (7 agents, 8 hooks, 6 rules, 14 skills) | Fast per-project safety hooks & parallel review agents | [poshan0126/dotclaude](https://github.com/poshan0126/dotclaude) |
| `GSD Core` | Phased spec/execute/verify harness | Large greenfield or multi-phase builds prone to context rot | [open-gsd/gsd-core](https://github.com/open-gsd/gsd-core) |
| `@playwright/cli` vs `playwright` plugin | Browser automation & UI testing | CLI for lower token overhead; plugin for built-in MCP | [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) |
| `ComposioHQ/awesome-claude-skills` | Community skill directory | Browsing domain skills beyond official packs | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) |

## Caveats

- **Never blind-install**: avoid telling Claude `"install this skill <repo-url>"` without reading `SKILL.md`, hooks, and `LICENSE` first; hooks execute shell commands on your machine.
- **Licensing differs**: in `anthropics/skills`, `example-skills` are Apache 2.0 while `document-skills` are source-available under Anthropic's own terms (as of 2026-11-27).
- **Deprecated / renamed packages (as of 2026-11-27)**: `gsd-build/get-shit-done` (`get-shit-done-cc`) is archived and deprecated—use `open-gsd/gsd-core` (`@opengsd/gsd-core`). Use `ralph-loop@claude-plugins-official` (not `ralph-wiggum`). `mendableai/firecrawl` moved to `firecrawl/firecrawl`.
- **Unverified / not published**: a built-in `"summarize"` skill mentioned in one video is not present in `anthropics/skills` or `claude-plugins-official` (as of 2026-11-27). The exact repos behind `@taki.gpt`'s marketing and NotebookLM mentions were not named in the video; `coreyhaines31/marketingskills` and `teng-lin/notebooklm-py` are best-matching community repos.
- **Versions checked 2026-12-06**: all `@claude-plugins-official` names above were confirmed in the marketplace manifest; npm packages `@playwright/cli`, `firecrawl-cli`, `vercel`, `supabase` and `@opengsd/gsd-core` exist under those names. Re-check names in `/plugin` before installing.
- **Safety & limits**: always pass `--max-iterations` to `/ralph-loop` so loops cannot run unbounded. Restrict permissions before letting Playwright submit forms or make purchases.

## Credits

- Ten Claude Code plugins and CLIs: video by `@chase.h.ai` (https://www.instagram.com/reel/DVryCC1jfi1/); docs: [open-gsd/gsd-core](https://github.com/open-gsd/gsd-core), [teng-lin/notebooklm-py](https://github.com/teng-lin/notebooklm-py), [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl), [coleam00/excalidraw-diagram-skill](https://github.com/coleam00/excalidraw-diagram-skill), [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli)
- Five Claude skills for beginners: video by `@taki.gpt` (https://www.instagram.com/reel/DWbq-oRNwE1/); docs: [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills), [obra/superpowers](https://github.com/obra/superpowers), [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)
- Five day-one Claude skills: video by `@askdandonovan` (https://www.instagram.com/reel/DWx3X6lCe7K/); docs: [anthropics/skills](https://github.com/anthropics/skills), [vercel-labs/skills](https://github.com/vercel-labs/skills)
- Four add-ons (sequential thinking, Superpowers, Context7, Code Simplifier): video by `@askmichia` (https://www.instagram.com/reel/DW3vpuvEaFk/); docs: [@modelcontextprotocol/server-sequential-thinking](https://www.npmjs.com/package/@modelcontextprotocol/server-sequential-thinking), [Claude Code MCP docs](https://code.claude.com/docs/en/mcp)
- dotclaude `.claude` setup kit: video by `@codenameposhan` (https://www.instagram.com/reel/DYOHeVLPqzN/); docs: [poshan0126/dotclaude](https://github.com/poshan0126/dotclaude)
- Five official Anthropic plugins: video by `@codenameposhan` (https://www.instagram.com/reel/DZG-2jlN7hu/); docs: [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)
- Five plugins (Superpowers, Frontend Design, Playwright, Ralph Loop, Context7): video by `@gusvandee` (https://www.instagram.com/reel/Dbdzk-8h-3w/); docs: [ralph-loop plugin](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop)
