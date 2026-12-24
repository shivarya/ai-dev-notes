---
title: SpannerCG, Google Cloud's open-source code graph that coding agents query over MCP instead of searching files
summary: SpannerCG indexes a repo once into a graph of symbols, calls and imports, and Claude Code, Codex or Antigravity query it over MCP, which Google says cuts tokens by up to 50% and tool calls by up to 65% on large projects.
tags: [spannercg, code-graph, mcp, claude-code, codex, antigravity, google-cloud, spanner, tokens, context]
source_url: https://www.instagram.com/reel/DhQhY-iIaCD/
author: "@moresaraev"
posted: 2026-12-22
use_when: Claude Code burns tokens searching a large codebase; onboarding an agent to a big or multi-repo project; comparing code-graph or repo-map MCP tools for agents
accuracy: verified
reviewed: 2026-12-24
---

## TL;DR
Google Cloud open-sourced SpannerCG. It reads a whole project once and builds a map of how the code connects. A coding agent then asks that map over MCP instead of grepping through files, so it sees what a change will affect before making it. Google's own tests on large projects showed up to 65% fewer agent steps.

## Key points
- The problem it targets: the reel says an agent can spend up to 60% of its work just searching files.
- SpannerCG indexes the project once into a graph; agents (Claude Code, Codex, Google Antigravity) query it over MCP.
- The graph shows the "blast radius" of a change: what calls what, what imports what.
- Google's figure: up to 65% fewer steps on big projects in its own tests. The caption's "cut your Claude Code usage by up to half" matches Google's token claim (see research).
- Runs on your own computer, or one shared instance serves a whole team.

## Details
**Tools & links mentioned**
- SpannerCG (Spanner Code Graph), open source from Google Cloud.

**How to apply**
- Try it on a large repo where the agent keeps searching; a small repo gains little from a graph.
- Measure: run the same task with and without it and compare tokens and tool calls (`/usage`, `/context`).

## Filled in from research
- Repo: [cloudspannerecosystem/spannercg](https://github.com/cloudspannerecosystem/spannercg), MIT licence, created 2026-11-30, about 3.5k stars and active (last push 2026-12-23). Needs Node.js 22.16 or later.
- Google's announcement (19 Dec 2026) says agents used up to 50% fewer tokens and made up to 65% fewer tool calls in its internal A/B tests. [Google Cloud blog](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner), [codelab](https://codelabs.developers.google.com/spannercg-code-graphs-ai-agents). Independent early tests were reported as mixed. [AI Weekly](https://aiweekly.co/alerts/google-open-sources-spannercg-says-agents-use-50-fewer-tokens)
- The graph stores symbols and relationships (calls, imports, extends, contains, instantiates, references, decorates) plus source files. [Digital Today](https://www.digitaltoday.co.kr/en/view/142009/google-unveils-spannercg-cut-ai-coding-agent-tokens-by-up-to-50-percent)
- Claude Code plugin install (from the README):
  ```bash
  claude plugin marketplace add cloudspannerecosystem/spannercg
  claude plugin install spannercg@spannercg
  ```
  Then ask the agent to "Set up SpannerCG" or run `/spannercg:spannercg-setup`. Other agents: `npm i -g @google-cloud/spannercg`, then `spannercg connect`.
- Running it alone, with no Google Cloud project: start Spanner Omni in Docker, then `spannercg setup --backend omni`, and in the project `spannercg census` and `spannercg index --store-source`. The README's Docker command uses `--network host` and suggests about 16 GB RAM at 4 CPUs (or `--cpus=2` on smaller machines). The README covers Linux and macOS; Windows is not described. Reports say the Spanner Omni Developer Edition is free for 90 days. [README](https://github.com/cloudspannerecosystem/spannercg#run-locally-with-spanner-omni-instead-of-cloud-spanner)
- The "free" in the reel holds for the tool itself; a shared team instance runs on paid Cloud Spanner.
