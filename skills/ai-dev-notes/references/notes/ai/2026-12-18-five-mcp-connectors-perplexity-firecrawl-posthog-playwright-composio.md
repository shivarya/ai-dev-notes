---
title: Five MCP connectors a creator recommends adding to Claude - Perplexity, Firecrawl, PostHog, Playwright and Composio
summary: Perplexity for live web research, Firecrawl to scrape sites, PostHog for product analytics and bugs, Playwright to drive a browser, and Composio to connect many apps through one server, with the official setup command for each.
tags: [mcp, connectors, claude-code, perplexity, firecrawl, posthog, playwright, composio, rube, web-scraping, browser-automation, analytics]
source_url: https://www.instagram.com/reel/DhE2KUFsBCv/
author: "@emricbuilds"
posted: 2026-12-18
use_when: choosing MCP servers for a new Claude Code setup; Claude needs live web research, scraping, browser testing or product analytics; wiring Claude to many SaaS apps at once
accuracy: verified
reviewed: 2026-12-24
---

## TL;DR
A hype-style list ("never use Claude until you add these five") of five connectors, each with a one-line pitch. The reel offers a single setup prompt for all five in exchange for a comment; the official commands below do the same job.

## Key points
1. **Perplexity:** deep research and real-time information from the web.
2. **Firecrawl:** lets Claude scrape and copy any website, pull brand assets and do competitor research.
3. **PostHog:** product analytics; finds bugs and where you lose customers. The reel says it can "automatically upgrade your website"; that overstates it.
4. **Playwright:** controls a browser, fills forms, tests websites and uses sites that have no AI connection.
5. **Composio:** connects many apps through one server instead of one connector per app.

## Details
**How to apply**
- Add only the connectors a project needs. Each server's tool list takes context, and scrapers and browser tools read untrusted pages.
- Perplexity and Firecrawl need paid API keys or credits; Playwright runs locally for free.

## Filled in from research
Official Claude Code commands (each from the maker's own docs):
- Perplexity (hosted, OAuth or API key): `claude mcp add --transport http perplexity https://api.perplexity.ai/mcp`. Local alternative: `claude mcp add perplexity --env PERPLEXITY_API_KEY="your_key" -- npx -y @perplexity-ai/mcp-server`. [Perplexity docs](https://docs.perplexity.ai/guides/mcp-server)
- Firecrawl: `claude mcp add firecrawl -e FIRECRAWL_API_KEY=your-api-key -- npx -y firecrawl-mcp`. Keep the key in an environment variable rather than in the URL. [Firecrawl Claude Code guide](https://docs.firecrawl.dev/developer-guides/mcp-setup-guides/claude-code)
- PostHog: `npx @posthog/wizard mcp add` (wizard, OAuth), or `claude mcp add --transport http posthog https://mcp.posthog.com/mcp -s user`, then `/mcp` to log in. EU accounts use `https://mcp-eu.posthog.com/mcp`. [PostHog docs](https://posthog.com/docs/model-context-protocol/claude-code)
- Playwright (Microsoft): `claude mcp add playwright npx @playwright/mcp@latest`. [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)
- Composio: its hosted "Rube" server, `claude mcp add --transport http rube -s user "https://rube.app/mcp"`, then `/mcp` to sign in; or the plugin `/plugin install composio-mcp@composio`. App counts quoted range from 500 to 1,000+. [Composio Claude Code plugin docs](https://docs.composio.dev/docs/claude-code-plugin)
- Related notes: Firecrawl also appears in [ten Claude Code plugins and CLIs to try](2026-03-11-ten-claude-code-plugins-and-clis-to-try.md), and Composio in [five Claude skills for beginners](2026-03-28-five-claude-skills-every-beginner-should-install.md).

Note: Claude in Chrome and the desktop app's built-in browser already cover much of what Playwright MCP does here; Playwright is still the one to use for scripted, repeatable tests.
