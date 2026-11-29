---
title: Cloudflare Code Mode and programmatic tool calling - agents writing code instead of one tool call at a time
summary: Explains why big MCP tool lists eat context and how Cloudflare's Code Mode (tools exposed as a TypeScript API, model writes one script run in a sandbox) cut 2,500 endpoints from about 1.17 million tokens to about 1,000; Anthropic's equivalent is programmatic tool calling.
tags: [mcp, code-mode, cloudflare, programmatic-tool-calling, agents, context, tokens, anthropic-api]
source_url: https://www.instagram.com/reel/Df9VMkRiml0/
also_from: [https://www.instagram.com/reel/DfChx__IAFC/, https://www.instagram.com/reel/DgAofynuows/]
author: "@duncanrogoff"
posted: 2026-11-20
use_when: an agent has many MCP tools and context fills up; designing tool use for an API-based agent; deciding between MCP tools and letting the model write code; building with the Claude API and many tools; deciding whether to turn on Claude Code's experimental Code Mode
accuracy: verified
reviewed: 2026-11-29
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

## Update 2026-11-29 (from @rollins.io)
A worked example of the cost ([reel](https://www.instagram.com/reel/DfChx__IAFC/), posted 28 Oct 2026). The job: turn a raw video into a reel and post it to Instagram, with tools for transcribe, cut silences, remove filler words, crop to vertical, captions, audio, upload, publish and clean up.
- **With plain MCP tool calls:** 12 round trips (including repeated status checks while Instagram processes the upload). Each round trip rereads the tool list, the prompt and every result so far, including a 6,000-token transcript the model never needed. About **190,000 tokens** to post one video.
- **With the same tools behind a Python SDK in a code sandbox:** the model writes one script; the transcript stays in a variable, polling is a `while` loop, clean-up is a `finally` block, and only the post link comes back. **1 round trip, about 17,000 tokens.**
- His line: "stop using your model as a for loop. Give it a runtime." He cites Anthropic's article making the same case, where one workflow drops from 150,000 tokens to 2,000.

## Update 2026-11-29 (from @virex.explains)
A second explainer ([reel](https://www.instagram.com/reel/DgAofynuows/), posted 21 Nov 2026) repeats Cloudflare's figures (2,500+ endpoints, about 1.17 million tokens of definitions down to about 1,000, "99.9% fewer input tokens") and adds:
- Anthropic's Google Drive → Salesforce example: the whole meeting transcript passes through the model twice, about 50,000 extra tokens for a two-hour meeting.
- Claude's programmatic tool calling used 37% fewer tokens on complex research tasks.
- **When to use it:** if an agent juggles dozens of tools, let it write code; for 3 or 4 tools, normal calls are fine.
- **MCP is not dead:** Cloudflare's Code Mode is itself an MCP server, and Anthropic framed its work as code execution *with* MCP. MCP stops being the buttons and becomes the wiring.
- From the caption: Cloudflare first described Code Mode in September 2025 (Kenton Varda and Sunil Pai), arguing models have read far more real code than tool calls. The Cloudflare MCP server's code runs in a Dynamic Worker isolate (a light V8 sandbox, no file system, no environment variables, outbound requests off by default). Anthropic measured 58 tools from five MCP servers at about 55,000 tokens before a conversation starts, saw setups reach 134,000, and its Tool Search Tool (loading tools on demand) cut that by about 85%. Block's agent goose added a Code Mode extension in v1.17.0 that still uses MCP underneath. Advice: count what your tool list costs before the agent reads a single request.

**Filled in from research (2026-11-29)**
- Anthropic's article is "Code execution with MCP: building more efficient agents" ([anthropic.com/engineering/code-execution-with-mcp](https://www.anthropic.com/engineering/code-execution-with-mcp)); its 150,000 → 2,000 token figure (98.7%) is for one example workflow, and independent tests report smaller gains.
- Tool Search Tool and the 55K / 134K figures: [Anthropic, advanced tool use](https://anthropic.com/engineering/advanced-tool-use).
- Cloudflare's first post: "Code Mode: the better way to use MCP", Kenton Varda and Sunil Pai, 26 Sep 2025 ([blog.cloudflare.com/code-mode](https://blog.cloudflare.com/code-mode/)).
- goose v1.17.0 shipped Code Mode as a platform extension that wraps other extensions as JavaScript modules; the goose team's post says it does not replace MCP ([goose blog](https://goose-docs.ai/blog/2025/12/21/code-mode-doesnt-replace-mcp)).
- **Claude Code now has its own Code Mode** (experimental, off by default): Claude writes a JavaScript script that makes several tool calls and Claude Code runs it in the session. Turn it on with `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` ([Claude Code docs](https://code.claude.com/docs/en/code-mode)). See also [Ten Claude upgrades from November 2026](2026-11-27-ten-claude-upgrades-november-2026-roundup.md).
