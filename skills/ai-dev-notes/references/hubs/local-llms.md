---
title: Hub - running LLMs locally
summary: Compares the saved notes on running models locally, with an 8 GB VRAM consumer GPU as the yardstick.
tags: [hub, local-llm, ollama, quantization, gpu]
use_when: setting up a local or private LLM; choosing a model for an 8 GB GPU; asked whether a big open model can run locally
updated: 2026-11-25
---
## Start here

On an 8 GB VRAM GPU: run **llmfit** first to see which models fit ([llmfit, a terminal tool that tells you which local LLMs your hardware can run](../notes/learning/2026-02-26-llmfit-find-which-local-llms-run-on-your-hardware.md)), then install **Ollama** and pull a small model it recommends ([Installing Ollama to run open-source LLMs locally](../notes/learning/2025-05-03-installing-ollama-to-run-local-llms.md)). The bigger-model notes (Qwen3.8-27B needs ~24 GB VRAM; Colibri needs ~400 GB of SSD) are not practical on 8 GB and are kept as reference.

## Compared

The accuracy column comes from each note's review.

| Item | What it's for | Accuracy | Note |
|---|---|---|---|
| llmfit | which local models fit your hardware | verified | [note](../notes/learning/2026-02-26-llmfit-find-which-local-llms-run-on-your-hardware.md) |
| Ollama | install and run local models | verified | [note](../notes/learning/2025-05-03-installing-ollama-to-run-local-llms.md) |
| Qwen3.8-27B | local coding model for a 24 GB GPU | verified | [note](../notes/ai/2026-08-18-qwen3-8-27b-local-coding-model-rtx-3090.md) |
| Colibri | stream a huge MoE model from SSD | verified | [note](../notes/ai/2026-08-10-colibri-run-744b-moe-model-from-ssd.md) |
| TurboQuant | KV-cache compression explained | verified | [note](../notes/ai/2026-04-20-turboquant-kv-cache-compression-explained.md) |
| Hugging Face Upskill | skill files that help small models | mostly-right | [note](../notes/learning/2026-01-29-huggingface-upskill-skill-files-for-small-local-models.md) |
| Synthetic data + LoRA | teach a small model one job | verified | [note](../notes/ai/2026-11-13-distilling-frontier-model-into-small-model-with-lora.md) |

## Overlaps and conflicts

- Colibri and the weekly roundup describe the same streaming-from-SSD idea.

## Open gaps

- Colibri's real speed on an 8 GB consumer GPU is unknown and its repo has had no independent security review.
