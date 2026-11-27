---
title: Colibri, running a 744B mixture-of-experts model from SSD on a 25 GB laptop
summary: Colibri is an open-source C inference engine that keeps the always-used parts of a huge mixture-of-experts model in RAM and streams the rest from SSD; it works without a GPU but the reel's own caption admits it needs about 400 GB of disk and runs at roughly 0.05 to 0.1 tokens per second when cold.
tags: [colibri, local-llm, moe, glm, inference, ssd, openai-compatible, github]
source_url: https://www.instagram.com/reel/Db3Z9oDjiqN/
author: "@automatrix.ia"
posted: 2026-08-10
use_when: wanting to run large open models locally on limited RAM or without a GPU; looking for an OpenAI-compatible local server
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
An Italian developer's open-source project, Colibri, runs GLM-5.2 (744B parameters, mixture of experts) on a laptop with about 25 GB of RAM and no GPU by keeping the active part resident and streaming experts from the SSD, like streaming a film rather than downloading it. The caption is the honest part: it is a proof of access, not fast laptop inference.

## Key points
- Claim: GLM-5.2, 744B parameters, run fully offline on a 25 GB RAM laptop with no GPU.
- Method: keep roughly 9.9 GB resident (the "thinking" core) and stream the routed experts from SSD on demand. Caption says 19,456 routed experts; the voiceover says 21,000, so the exact count is uncertain.
- Setup (as narrated): clone the repo, run the setup file, no Python or PyTorch needed, download the model to your drive.
- Server mode: change one line (the base URL) so tools that talk to OpenAI talk to the local model instead, dropping API cost to zero.
- Caveats (caption): the current recommended model container needs about 400 GB of storage, and the original laptop managed only about 0.05 to 0.1 tokens per second when cold.
- Commenters: one says the link did not open; another says the repo has security issues and that it is an established expert-offloading technique that is not usable without a GPU. The "security issues" claim is unverified.

## Details
**Tools & links mentioned**
- Colibri: https://github.com/JustVugg/colibri
- GLM-5.2 (the model), a local OpenAI-compatible server

**How to apply**
Good for experiments and for models that fit your RAM and disk. For interactive use, pick a smaller model from Colibri's list and a fast NVMe drive rather than the 744B one.

## Filled in from research
From the [Colibri README](https://github.com/JustVugg/colibri) (fetched):
- It is an inference engine written in C for large MoE models: always-used parts in RAM, hot experts cached on the GPU if present, the rest on disk. CPU-only works; GPU is optional (CUDA or Vulkan back ends).
- Setup: Windows, download the ZIP and run `START-HERE.bat`; Linux and macOS, clone and run `./start-here.sh`. The script checks hardware, recommends a model that fits, builds or downloads the engine, downloads the model (resumable) and starts a server with a browser dashboard. Minimum 8 GB RAM (16 GB recommended) and about 22 GB free disk for the smallest model.
- GLM-5.2 specifically: about 429 GB of disk and 16 to 24 GB of RAM. Reported speeds for GLM-5.2: 0.05 to 0.1 tokens/s cold on a 25 GB laptop, 1.83 on a 128 GB Ryzen AI Max+ 395, about 9 on six RTX 5090s. Smaller models listed run much faster (for example Qwen3.6-35B-A3B at 6 tokens/s on CPU, 30 with CUDA on an RTX 3070 system); the README says the disk sets the speed for large models.
- Server: `coli serve` exposes an OpenAI-compatible base URL at `http://127.0.0.1:8000/v1` (chat completions, completions, models, streaming) and an Anthropic-compatible `/v1/messages` endpoint, so coding tools can use it as a provider.
- Supported models include GLM-5.2/5.3, Kimi K3, DeepSeek V4 Flash, Qwen3.x and others, and GGUF imports. Licence: Apache 2.0, while each model keeps its own licence.
- Not checked: the commenter's security claim. The README says little about security beyond an optional `COLI_API_KEY` and limits on file handling. Read the setup script before running it.
