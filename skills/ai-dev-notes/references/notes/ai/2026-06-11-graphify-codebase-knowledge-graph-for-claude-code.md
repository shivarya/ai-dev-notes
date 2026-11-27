---
title: Graphify, a codebase knowledge graph to save Claude Code tokens
summary: Graphify builds a knowledge graph of your repo so Claude Code understands relationships before opening files, with a slash command, graph queries, an auto-rebuild commit hook, and a pointer to Dev Swarm for parallel agents.
tags: [claude-code, graphify, knowledge-graph, tokens, codebase, devswarm]
source_url: https://www.instagram.com/reel/DZbuFiNMvyh/
author: "@codenameposhan"
posted: 2026-06-11
use_when: working on a large codebase with Claude Code; Claude is burning tokens grepping and reading files; onboarding to an unfamiliar repo; running several Claude Code agents in parallel branches
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
Graphify turns a codebase into a knowledge graph so Claude Code can see auth flows, dependencies, service connections and call paths before opening files, cutting wasted tokens from blind file reading. The reel says it is free and open source.

## Key points
- **Install (as spoken):** "pip install graphify" and "graphify claude install". See research: the PyPI package name is actually `graphifyy`.
- **Use in Claude Code:** `/graphify`; ask questions with `/graphify query "show the auth flow"` (shown on screen, with Claude answering from graph traversal).
- **Outputs:** interactive HTML graph, a markdown report, queryable JSON.
- **Auto-rebuild:** `graphify hook install` rebuilds the graph on every commit, avoiding stale context.
- **Languages:** 28, including Python, TypeScript, Go, Rust, Java, C++, SQL, Terraform and Apex.
- **Extra plug:** Dev Swarm (devswarm.ai) for running multiple Claude Code agents in parallel branches with isolated VS Code environments (the creator's recommendation, effectively a sponsor-style mention).
- The creator calls it "Y Combinator backed"; not verified.

## Details
**Tools & links mentioned**
- Graphify; Claude Code; Dev Swarm (devswarm.ai)

**How to apply**
1. Install Graphify and run its Claude install step.
2. In Claude Code run `/graphify` on the repo.
3. Query with `/graphify query "..."`.
4. Optionally `graphify hook install` to rebuild on commits.

## Filled in from research
- Official repo appears to be https://github.com/safishamsi/graphify; the PyPI package is `graphifyy` (double y) and the command is `graphify`. Install route in the README: `uv tool install graphifyy && graphify install` (pipx or pip as alternatives; pip may cause PATH problems on Mac/Windows). Requires Python 3.10+. Source: https://pypi.org/project/graphifyy/0.3.0/ and https://github.com/safishamsi/graphify
- `graphify claude install` writes a CLAUDE.md section and a PreToolUse hook that fires before Glob and Grep calls. A reviewer noted graph queries help with reading code, not writing it. Source: https://claudelog.com/claude-code-mcps/graphify and a Medium review (https://medium.com/@n913239/let-claude-see-your-project-first-turning-a-codebase-into-a-knowledge-graph-with-graphify-9142daf79d8f)
- Other repos named Graphify exist (for example Graphify-Labs/graphify); verify before installing. Check the current README since commands vary across versions.

## Review 2026-11-27
- The official repo is now [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify), and `safishamsi/graphify` redirects there. The warning above that Graphify-Labs is a different project is wrong. Site: graphify.com. Docs: docs.graphify.com.
- The "Y Combinator backed" claim is confirmed. The README shows a YC S26 badge linking to ycombinator.com/companies/graphify-labs.
- Current install: `uv tool install graphifyy` (or `pipx install graphifyy`), then `graphify install`, which sets up Claude Code by default. For a per-project install, use `graphify claude install --project`. It now needs Python 3.11.5 to 3.14, not 3.10+.
- Queries are `graphify query "<question>"` and `graphify path A B`. It now supports about 40 languages through tree-sitter. `graphify hook install` is not in the current README, so check the docs before relying on it. Source: [README](https://github.com/Graphify-Labs/graphify)
