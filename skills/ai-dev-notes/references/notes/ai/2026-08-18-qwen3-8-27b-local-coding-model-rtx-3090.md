---
title: Qwen3.8-27B: an open-weight local coding model that fits a 24GB GPU
summary: Alibaba's open-weight Qwen3.8-27B (Apache 2.0, multimodal, 262K context) is pitched as "Opus at home" on a used RTX 3090, with caveats about vendor benchmarks and memory headroom.
tags: [qwen, local-llm, open-weight, coding-agent, rtx-3090, quantization, vllm, ollama]
source_url: https://www.instagram.com/reel/DcMKzs-A1gR/
author: "@romippatel"
posted: 2026-08-18
use_when: choosing a local or private coding model; sizing a GPU for local LLMs; wanting a coding agent without usage limits
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
Qwen3.8-27B went open-weight under Apache 2.0. It takes images and video as well as text, has a 262K context window and is aimed at agentic coding. Quantized it needs about 17 GB, so a used RTX 3090 (about $700) or a decent Mac can run it.

## Key points
- Alibaba's figure: 61.7 on SWE-bench Pro, above Claude Opus 4.6 Max. These are the vendor's own numbers, not independent ones; the caption notes Opus 4.6 is an older model with two newer Anthropic flagships since.
- Full-quality memory: about 56 GB of GPU memory. Compressed (quantized): about 17 GB.
- The 17 GB is weights only; very long contexts add KV cache on top. Caption advice: plan 24 GB as the floor.
- Hardware: used RTX 3090 around $700, or a Mac; total roughly $2,000 for a setup.
- Serve with vLLM, SGLang or Ollama for a private coding agent without usage limits.

## Details
**Tools & links mentioned**
- Qwen3.8-27B, vLLM, SGLang, Ollama.

**How to apply**
- Check VRAM first: 24 GB minimum for the quantized model plus context.

## Filled in from research
Search results broadly confirm the reel: Alibaba released it around mid-August 2026 (dense, multimodal, Apache 2.0, on Hugging Face and ModelScope); 61.7 vs 53.4 for Opus 4.6 Max on SWE-bench Pro is Alibaba-reported (one source notes differing harnesses); the 4-bit build fits a 24 GB card with GGUF about 17 GB; Opus 4.6 Max still leads on some tasks (e.g. Terminal-Bench 2.1); no independent reproduction reported yet. Sources: https://www.morphllm.com/qwen-3-8 , https://datanorth.ai/news/alibaba-releases-qwen3-8-27b , https://codersera.com/blog/qwen-3-8-27b-complete-guide-2026/amp/ . Official model page not opened.
