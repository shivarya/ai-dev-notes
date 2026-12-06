---
name: run-local-llm
description: Sizes hardware, selects open-weight models, and runs local LLMs using llmfit, Ollama, Open WebUI, vLLM, SGLang and Colibri. Use when the user asks "which local model can my PC run", "how much VRAM do I need", wants offline or zero-API-cost chat or coding, is installing Ollama or Open WebUI, wants to serve Qwen3.8-27B to a coding agent over an OpenAI- or Anthropic-compatible endpoint, or wants to try large MoE models streamed from SSD without a big GPU. For PDF parsing and RAG pipelines, see rag-document-pipeline.
---

# Run Local LLMs

Size your RAM, CPU, GPU, and disk before downloading multi-gigabyte weights, then match the runtime to your hardware—from small 4B models on consumer GPUs to 27B coding models on 24 GB VRAM or SSD-streamed Mixture-of-Experts (MoE) models without a GPU.

## When to use / when not to

**Use when:**
- Checking which local model sizes and quantizations fit a machine before downloading weights.
- Setting up offline, zero-API-cost inference with Ollama and optionally Open WebUI.
- Serving an OpenAI- or Anthropic-compatible local coding model such as `Qwen3.8-27B` on a 24 GB+ VRAM GPU.
- Experimenting with huge MoE models (for example `GLM-5.2`) streamed from NVMe SSD when VRAM is limited or absent.

**Do not use when:**
- Using hosted cloud LLM APIs rather than local weights.
- Building document parsing or retrieval-augmented generation (RAG) pipelines (see `rag-document-pipeline`).

## Steps

Before installing, check the official repo or docs and get the user's OK.

### 1. Check hardware fit first (`llmfit`)

Install `llmfit` via a package manager rather than piping remote shell scripts where possible:

```bash
# Windows
winget install --exact --id AlexsJones.llmfit
# or: scoop install llmfit

# macOS / Linux
brew install llmfit
# or via uv (run without permanent install): uvx llmfit
```

Inspect your hardware and benchmark any already-running provider (Ollama, vLLM, llama.cpp, LM Studio, or MLX):

```bash
llmfit                  # Interactive TUI scoring models by quality, speed, fit, and context
llmfit fit              # Ranked table for current hardware
llmfit recommend --json # Machine-readable recommendations
llmfit info "<model>"   # Memory and quantization details for one model
llmfit bench            # Measure real tok/s and TTFT against a running local runtime
llmfit doctor           # Check environment and provider connectivity
llmfit serve --port 8787
```

### 2. Pick a runtime and model tier

| Hardware tier | Recommended path | Notes |
|---|---|---|
| 8 GB VRAM GPU or CPU-only laptop | **Ollama** + small model (e.g. `gemma3`, ~3.4 GB) | Fast interactive responses; add Open WebUI for browser chat. |
| 24 GB VRAM GPU (e.g. RTX 3090) or 32 GB+ unified-memory Mac | **Ollama** (or llama.cpp) + 4-bit `Qwen3.8-27B` | 4-bit GGUF is ~17-18 GB; context length is limited by the VRAM left for KV cache. |
| 32 GB+ Blackwell GPU (e.g. RTX 5090) or datacenter GPUs | **vLLM** or **SGLang** + an NVFP4/FP8 or BF16 checkpoint | Full BF16 weights are ~54 GB; vLLM's default recipe uses 8x H200. |
| No GPU / limited RAM + large fast NVMe SSD | **Colibri** (`JustVugg/colibri`) | Streams MoE experts from SSD; viable for smaller MoE models, proof-of-access only for 744B models. |

### 3. Install and run models with Ollama (+ optional Open WebUI)

Install Ollama from [ollama.com/download](https://ollama.com/download) or via official CLI installers:

```bash
# Linux
curl -fsSL https://ollama.com/install.sh | sh
```

```powershell
# Windows (PowerShell)
irm https://ollama.com/install.ps1 | iex
```

Run a model from the Ollama library or pull a GGUF directly from Hugging Face:

```bash
ollama run gemma3                                       # Downloads default 4B (~3.4 GB) on first run
ollama list                                             # Show installed models
ollama run hf.co/{username}/{repository}                # Direct Hugging Face GGUF (default quant)
ollama run hf.co/{username}/{repository}:IQ3_M          # Specific quantization tag
```

To add a browser UI with built-in document RAG over Ollama, run **Open WebUI** (`http://localhost:8080` via pip, or `http://localhost:3000` via Docker):

```bash
# Python (recommended Python 3.12)
pip install open-webui
open-webui serve

# Docker (connecting to Ollama on the host)
docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main
```

### 4. Serve `Qwen3.8-27B` for local coding (24 GB+ VRAM)

`Qwen3.8-27B` (`Qwen/Qwen3.8-27B`, Apache 2.0) is a dense multimodal model (text, image, video) with a 262,144-token native context (extensible to 1M). Thinking mode is on by default. Plan 24 GB VRAM as the floor for 4-bit runs; vLLM and SGLang commands below assume a GPU that fits the chosen checkpoint.

```bash
# Option A: Ollama (API on http://localhost:11434); default tag is 4-bit, see ollama.com/library/qwen3.8 for others
ollama run qwen3.8:27b
```

```bash
# Option B: vLLM (OpenAI-compatible API on http://localhost:8000/v1); BF16 base command from the vLLM recipe
# For one consumer Blackwell card, the recipe lists NVFP4 builds (e.g. unsloth/Qwen3.8-27B-NVFP4) instead
pip install vllm
export VLLM_USE_RUST_FRONTEND=1
vllm serve "Qwen/Qwen3.8-27B" \
  --tensor-parallel-size 1 \
  --enable-auto-tool-choice \
  --tool-call-parser qwen3_coder \
  --reasoning-parser qwen3
```

```bash
# Option C: SGLang (OpenAI-compatible API on http://localhost:30000/v1)
python3 -m sglang.launch_server \
  --model-path Qwen/Qwen3.8-27B \
  --host 0.0.0.0 \
  --port 30000
# For 4-bit NVFP4 weights (e.g., Blackwell GPUs): --model-path unsloth/Qwen3.8-27B-NVFP4
```

### 5. Stream MoE models from SSD with Colibri

Colibri (`JustVugg/colibri`, Apache 2.0) is a C inference engine that keeps core layers in RAM, caches hot experts on GPU (CUDA or Vulkan) if available, and streams remaining experts from SSD. Minimum 8 GB RAM (16 GB recommended) and ~22 GB disk for the smallest model.

1. Get the code and **read the setup script before executing it**. Linux / macOS:
   ```bash
   git clone https://github.com/JustVugg/colibri.git
   cd colibri
   ./start-here.sh          # ./start-here.sh --list shows models that fit
   ```
   Windows: download the repo ZIP, inspect `START-HERE.bat`, then run it.
   The script checks RAM/disk/GPU, recommends a fitting model, compiles the C engine, downloads weights (resumable), and starts the UI.
2. Later runs: rerun the same script, or use `coli serve` (API), `coli web` (browser chat) or `coli chat` (terminal); see the README for flags.
   - OpenAI base URL: `http://127.0.0.1:8000/v1`; Anthropic base URL: `http://127.0.0.1:8000` (`/v1/messages`).
   - Set `COLI_API_KEY` to require a key.

## Options compared

| Tool | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| **llmfit** | Hardware inspection, model scoring, and provider benchmarking | Before downloading any local model, or to benchmark active runtimes | [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) |
| **Ollama** | Easy local GGUF runner and REST API (`:11434`) | Fastest setup for single-user chat, CLI, and Hugging Face GGUFs | [ollama.com](https://ollama.com) |
| **Open WebUI** | Self-hosted browser chat UI with basic RAG | Wanting a ChatGPT-like UI on top of Ollama | [open-webui/open-webui](https://github.com/open-webui/open-webui) |
| **vLLM / SGLang** | High-throughput GPU serving with tool/reasoning parsers | Serving `Qwen3.8-27B` or similar weights to coding agents over `/v1` | [vllm.ai](https://docs.vllm.ai) / [sgl-project/sglang](https://github.com/sgl-project/sglang) |
| **Colibri** | Pure-C MoE inference streaming cold experts from SSD | Testing large MoE models (e.g. Qwen3.6-35B-A3B, GLM-5.2) without large VRAM | [JustVugg/colibri](https://github.com/JustVugg/colibri) |

## Caveats

- **Qwen3.8-27B benchmarks (as of Aug–Nov 2026):** Alibaba's 61.7 SWE-bench Pro score (vs. 53.4 for Claude Opus 4.6 Max) is vendor-reported; the model card says Qwen and other baselines ran in a Claude Code harness on a corrected task set while Opus 4.6 Max uses its officially reported score, so the numbers are not like-for-like; Opus 4.6 Max still led on Terminal-Bench 2.1, and no independent reproduction was reported in the reviewed research. BF16 weights are ~54 GB; 4-bit GGUF is ~17-18 GB plus KV cache (budget 24 GB+ VRAM).
- **Colibri speed and security (as of Nov 2026):** Running 744B `GLM-5.2` from SSD requires ~429 GB disk and 16–24 GB RAM and achieved only ~0.05–0.1 tok/s cold on a 25 GB RAM laptop (~1.83 tok/s on a 128 GB Ryzen AI Max+ 395; ~9 tok/s on 6× RTX 5090). Use smaller MoE models (e.g. `Qwen3.6-35B-A3B`, ~6 tok/s CPU / ~30 tok/s CUDA) for interactive work. A community commenter alleged security issues in Colibri; that claim is unverified, so inspect `start-here.sh` / `START-HERE.bat` before running and keep the server bound to `127.0.0.1`.
- **Remote install scripts:** Piping `curl ... | sh` or `irm ... | iex` executes downloaded code immediately; prefer `winget`, `scoop`, `brew`, or `uv` when available.

## Credits

- Colibri SSD MoE streaming: video by @automatrix.ia (https://www.instagram.com/reel/Db3Z9oDjiqN/); repo: https://github.com/JustVugg/colibri
- Qwen3.8-27B local coding setup: video by @romippatel (https://www.instagram.com/reel/DcMKzs-A1gR/); model card: https://huggingface.co/Qwen/Qwen3.8-27B; vLLM docs: https://docs.vllm.ai; vLLM recipe: https://recipes.vllm.ai/Qwen/Qwen3.8-27B; SGLang cookbook: https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen3.8-27B
- Installing Ollama & Open WebUI: video by @edhonour (https://www.instagram.com/reel/DJM4x16uQMY/); docs: https://ollama.com; Hugging Face Ollama guide: https://huggingface.co/docs/hub/ollama; Open WebUI: https://github.com/open-webui/open-webui
- llmfit hardware sizing: video by @sarang.tech (https://www.instagram.com/reel/DVOYpmGAQKS/); repo: https://github.com/AlexsJones/llmfit
