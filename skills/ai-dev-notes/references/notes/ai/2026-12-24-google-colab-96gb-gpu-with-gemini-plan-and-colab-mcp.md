---
title: Use a 96 GB cloud GPU through Google Colab with a Google AI plan, driven by Claude Code
summary: Google AI Pro and Ultra include monthly Colab compute units, and Google's Colab MCP server lets Claude Code work in a Colab notebook, including on a G4 (96 GB) runtime when one is available to you.
tags: [google-colab, gpu, colab-mcp, mcp, claude-code, gemini, google-ai-pro, cloud-gpu]
source_url: https://www.instagram.com/reel/DhVBmrnII_h/
author: "@contentlab.cc"
posted: 2026-12-24
use_when: a model, render or training job needs more GPU memory than the local PC has; looking for cheap cloud GPU time; connecting Claude Code to a notebook
accuracy: mostly-right
reviewed: 2026-12-26
---

## TL;DR
If you pay for a Google AI plan, you already have monthly Google Colab credits. Colab can offer a "G4" runtime with 96 GB of GPU memory, and Google's free Colab MCP lets Claude Code run work there. It is a limited allowance, not unlimited free use.

## Key points
1. Open Google Colab with the account that has the Gemini plan and create a notebook.
2. **Runtime > Change runtime type**, pick **G4**, save.
3. Give Claude Code the link to **Colab MCP** and ask it to install it.
4. Ask Claude for jobs your computer cannot do, such as running a large model or rendering heavy 3D animation.
5. Credits are monthly. The creator says work simply stops when they run out, so there is no surprise bill.

## Details
**Tools & links mentioned:** Google Colab, Colab MCP. The full guide is gated behind commenting "GPU".

## Filled in from research
- **Allowance:** AI Pro 200 compute units a month, Ultra 5x 1,000, Ultra 20x 2,000 ([Google AI plans](https://one.google.com/about/google-ai-plans/)). Plan benefits only apply in countries where Colab sells its paid option, and not during a free trial ([Colab FAQ](https://research.google.com/colaboratory/faq.html)).
- **How long that lasts:** Google publishes no hourly rate. Search results quote one AI Pro user measuring about 10 units an hour on G4, which would be about 20 hours a month. Treat it as a rough figure.
- **Is G4 on AI Pro?** Not confirmed from Google. The FAQ only promises more powerful GPUs "subject to availability", and one older secondary report said G4 was limited to Pro+.
- **When units run out:** the account falls back to the free-tier limits and the runtime can be terminated. Buying more is a separate Pay As You Go purchase ([FAQ](https://research.google.com/colaboratory/faq.html)).
- **Colab MCP** is Google's own [googlecolab/colab-mcp](https://github.com/googlecolab/colab-mcp) (Apache 2.0). It bridges a local agent to a Colab session open in your browser. It needs `uv`; the documented configuration is:

```json
"mcpServers": {
  "colab-mcp": {
    "command": "uvx",
    "args": ["git+https://github.com/googlecolab/colab-mcp"],
    "timeout": 30000
  }
}
```

- The repository's last push was 2026-06-23.
