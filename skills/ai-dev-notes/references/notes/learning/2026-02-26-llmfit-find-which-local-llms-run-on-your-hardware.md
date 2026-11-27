---
title: llmfit, a terminal tool that tells you which local LLMs your hardware can run
summary: llmfit checks your RAM, CPU and GPU and scores which on-device models will run well, which saves guesswork when choosing a local model.
tags: [llm, local-llm, on-device, llmfit, cli, github, hardware]
source_url: https://www.instagram.com/reel/DVOYpmGAQKS/
author: "@sarang.tech"
posted: 2026-02-26
use_when: setting up Ollama, LM Studio or llama.cpp; deciding which model size or quantization fits available VRAM and RAM
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
LLMfit is a terminal tool: it inspects your RAM, CPU and GPU, then tells you which models will work on your machine and gives each a score. The creator, who has an old Mac and wanted to know which vision-language model would run, recommends it.

## Key points
- Terminal (TUI) tool; the repo shown is `AlexsJones/llmfit`.
- Detects hardware, then scores models on quality, speed, fit and context (README text visible on screen).
- README on screen also mentions an interactive TUI (default) plus a classic CLI mode, multi-GPU setups, MoE architectures and speed estimation.
- Install line visible on screen: `curl -fsSL https://llmfit.axjns.dev/install.sh | sh`, which downloads a release binary from GitHub.

## Details
**Tools & links mentioned**
- llmfit (github.com/AlexsJones/llmfit)

**How to apply**
- Run it once on a new machine before downloading multi-GB model files.

## Filled in from research
Source: [github.com/AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) (MIT licence).
- **Install on Windows:** `winget install --exact --id AlexsJones.llmfit` or `scoop install llmfit`. Others: `brew install llmfit`, `uv tool install -U llmfit`, `uvx llmfit` (run without installing), Docker image `ghcr.io/alexsjones/llmfit`, or build with `cargo build --release`. The curl script is for macOS/Linux.
- **Commands:** `llmfit` (TUI), `llmfit recommend --json`, `llmfit fit` (ranked table), `llmfit info "<model>"`, `llmfit bench` (real tokens/sec against a running provider), `llmfit doctor`, `llmfit serve --port 8787` (web UI and REST API).
- **Hardware support:** NVIDIA CUDA, Apple Silicon, AMD ROCm, Intel oneAPI. Works with Ollama, llama.cpp, MLX, Docker Model Runner and LM Studio; considers quantizations such as GGUF, AWQ, GPTQ, EXL2.
- Note: piping a curl script to sh runs remote code; on Windows prefer winget/scoop or the Python route.
