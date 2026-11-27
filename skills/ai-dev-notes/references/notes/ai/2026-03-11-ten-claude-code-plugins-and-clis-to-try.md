---
title: Ten Claude Code plugins, skills and CLIs worth trying
summary: A ten-item list of tools to pair with Claude Code: Supabase CLI, skill-creator, GSD, notebooklm-py, Obsidian, Vercel CLI, Playwright CLI, GitHub CLI, Firecrawl and an Excalidraw diagram skill.
tags: [claude-code, cli, skills, gsd, notebooklm, obsidian, playwright, firecrawl, excalidraw, supabase, vercel]
source_url: https://www.instagram.com/reel/DVryCC1jfi1/
author: "@chase.h.ai"
posted: 2026-03-11
use_when: setting up a new Claude Code project; needing database/auth, deploy, browser automation, web scraping or diagram tooling from Claude Code; looking for a project-planning framework
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
Chase AI lists ten tools he recommends for Claude Code. The recurring theme: command-line tools suit coding agents well, so wire the CLIs of services you use into Claude Code.

## Key points
1. **Supabase CLI**: for databases and authentication.
2. **skill-creator (Anthropic)**: the "most powerful" one; creates skills and can test, benchmark and evaluate any existing skill.
3. **GSD (Get Shit Done)**: orchestration framework on top of Claude Code for new projects; breaks an idea into phases and avoids context rot.
4. **NotebookLM-Py**: CLI plus skill that connects NotebookLM to Claude Code so you can do NotebookLM tasks from the terminal.
5. **Obsidian**: run Claude Code inside your vault when using it as a personal assistant over many markdown files.
6. **Vercel CLI**: handle deployments and deployed projects from the terminal.
7. **Playwright CLI**: browser automation (fill forms, even buy things on Amazon, per the creator).
8. **GitHub CLI**: with Vercel, takes code from push to deployment.
9. **Firecrawl CLI and skill**: web scraping that returns data in an AI-friendly form.
10. **Excalidraw diagram skill (from Coleman, i.e. Cole Medin)**: point Claude at any data and it creates visuals.
- Caveat: Playwright-driven purchases and form-filling need careful permissioning.

## Details
**Tools & links mentioned**: see list. The creator's own guides are given by DM after commenting "agent".

## Filled in from research
- GSD: `npx get-shit-done-cc@latest` (choose Claude Code, global or local), then `/gsd:help`. Repo reported as `gsd-build/get-shit-done`; one article says the original package is no longer maintained and points to a successor, so check the repo first. Source: [GSD install docs](https://www.mintlify.com/gsd-build/get-shit-done/installation)
- NotebookLM-Py: [github.com/teng-lin/notebooklm-py](https://github.com/teng-lin/notebooklm-py) (linked from Chase AI's blog). Source: [chaseai.io blog](https://chaseai.io/blog/best-claude-code-plugins)
- Firecrawl plugin: `/plugin install firecrawl@claude-plugins-official` (source [github.com/mendableai/firecrawl](https://github.com/mendableai/firecrawl)). Source: [Firecrawl roundup](https://www.firecrawl.dev/blog/best-claude-code-plugins)
- Excalidraw diagram skill: [github.com/coleam00/excalidraw-diagram-skill](https://github.com/coleam00/excalidraw-diagram-skill); copy into `.claude/skills/excalidraw-diagram`; rendering to PNG uses Python via `uv`. Source: [docs](https://www.mintlify.com/coleam00/excalidraw-diagram-skill)

## Review 2026-11-27
- GSD has moved: `gsd-build/get-shit-done` is archived and the npm package `get-shit-done-cc` is deprecated. It now continues as GSD Core at [github.com/open-gsd/gsd-core](https://github.com/open-gsd/gsd-core). Install with `npx @opengsd/gsd-core@latest` (pick Claude Code, global or local), then `/gsd-new-project` for a new project or `/gsd-onboard` for an existing repo. Source: [archived repo README](https://github.com/gsd-build/get-shit-done), [GSD Core README](https://github.com/open-gsd/gsd-core).
- The Firecrawl repo is now [github.com/firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) (the mendableai link redirects). The `firecrawl` plugin is still in `claude-plugins-official`, as are `supabase`, `vercel`, `playwright`, `github` and `skill-creator`. Source: [official marketplace manifest](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json).
