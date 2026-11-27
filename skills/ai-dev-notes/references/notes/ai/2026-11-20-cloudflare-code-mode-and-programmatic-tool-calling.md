---
title: Cloudflare Code Mode and programmatic tool calling - agents writing code instead of one tool call at a time
summary: Explains why big MCP tool lists eat context and how Cloudflare's Code Mode (tools exposed as a TypeScript API, model writes one script run in a sandbox) cut 2,500 endpoints from about 1.17 million tokens to about 1,000; Anthropic's equivalent is programmatic tool calling.
tags: [mcp, code-mode, cloudflare, programmatic-tool-calling, agents, context, tokens, anthropic-api]
source_url: https://www.instagram.com/reel/Df9VMkRiml0/
author: "@duncanrogoff"
posted: 2026-11-20
use_when: an agent has many MCP tools and context fills up; designing tool use for an API-based agent; deciding between MCP tools and letting the model write code; building with the Claude API and many tools
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
The reel's hook ("MCP is officially cooked") is overstated; the caption itself says MCP isn't dead. The real point: instead of the model calling one tool, waiting, then calling the next, with every tool's definition loaded into context, you expose tools as a typed API and let the model write one script that chains them inside a sandbox.

## Key points
- Classic MCP flow: tool call 1 → back to the model → tool call 2 → back again; the tool manifest alone eats context.
- Cloudflare had 2,500 API endpoints; the old approach used about **1.17 million tokens** of tool definitions (creator says "on a single workflow").
- **Code Mode:** MCP tools are exposed as a TypeScript API; the model writes one script that chains them; it runs in a sandbox; only relevant results come back. Same job at about **1,000 tokens**.
- Anthropic has the same idea in Claude as **Programmatic Tool Calling**; the reel says Block's Goose is moving the same way.

## Details
**How to apply**
- If you build agents on the Claude API with many tools, look at programmatic tool calling instead of plain tool calls.
- If you use Cloudflare, connect its MCP server, which already works this way.

Note: the "comment LINK" offer is for Cloudflare's breakdown plus the creator's paid community; the breakdown is public (below). A commenter pointed out the same: "Just google cloudflare code mode".

## Filled in from research
- **Cloudflare's post:** "Code Mode: give agents an entire API in 1,000 tokens" by Matt Carey, 20 Feb 2026: [blog.cloudflare.com/code-mode-mcp](https://blog.cloudflare.com/code-mode-mcp/). The Cloudflare MCP server exposes just two tools, `search()` and `execute()`, at a fixed ~1,000 tokens regardless of endpoint count; Claude writes JavaScript against a typed API. Full schemas would be ~1.17M tokens (about 244K with only required parameters). Server URL: `https://mcp.cloudflare.com/mcp`. Docs: [Cloudflare's MCP servers](https://developers.cloudflare.com/agents/model-context-protocol/mcp-servers-for-cloudflare). Coverage: [InfoQ](https://infoq.com/news/2026/04/cloudflare-code-mode-mcp-server).
- **Anthropic Programmatic Tool Calling:** Claude writes code that calls your tools inside the code-execution container, avoiding a model round trip per call. Needs the code execution tool `code_execution_20260120` or later; mark tools with `allowed_callers: ["code_execution_20260120"]`. Not every model supports it (docs say check `capabilities.code_execution.supported` in the Models API; Haiku 4.5 does not). Docs: [platform.claude.com programmatic tool calling](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling); background: [Anthropic advanced tool use](https://anthropic.com/engineering/advanced-tool-use).
