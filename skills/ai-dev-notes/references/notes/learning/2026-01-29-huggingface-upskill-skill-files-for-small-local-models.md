---
title: Hugging Face Upskill, teaching small local models with skill files from a big model
summary: Upskill uses a large model to write a skill file and measures whether it helps a small local model, with a CUDA-kernel test going from 40% to 85% for one local model.
tags: [huggingface, upskill, agent-skills, local-llm, distillation, cuda, claude-skills]
source_url: https://www.instagram.com/reel/DUGXntdjA_Y/
author: "@arnitly"
posted: 2026-01-29
use_when: running small local models for coding; wanting to evaluate whether a skill file actually helps; writing SKILL.md files; cutting API costs
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
Hugging Face's open-source tool Upskill has a big model (the reel names Claude) write a "skill file", a structured guide to one hard task, which a small laptop-sized model then follows. In their CUDA-kernel test a cheap local model reportedly improved from 40% to 85% success.

## Key points
- Problem: small (3 to 7 billion parameter) local models are fast and private but fail hard tasks; frontier models cost a lot.
- Fix: large model writes the skill file; the small model reads it.
- Test: writing CUDA kernels, one of the hardest coding tasks; 40% to 85%.
- Links given by the creator in his comments: blog `https://huggingface.co/blog/upskill`, repo `https://github.com/huggingface/upskill`.
- Commenters' caveats: 3 to 7B models may follow long instructions poorly (one says 20B+ is needed), it resembles distillation/RAG rather than fine-tuning, and response time can be slow locally.
- The reel's framing ("brain transplant", free PhD-level intelligence) is overstated.

## Details
**Tools & links mentioned**: Upskill, Hugging Face, Agent Skills format, Claude, local models.

## Filled in from research
From the Hugging Face blog ([huggingface.co/blog/upskill](https://huggingface.co/blog/upskill)):
- A teacher model (e.g. Claude Opus 4.5) completes the task; Upskill turns the task or trace into a skill directory (`SKILL.md` plus `skill_meta.json`) following the Agent Skills spec, so Claude Code, Codex and Cursor can load it too.
- It generates test cases and compares a student model with and without the skill ("skill lift").
- Commands: `pip install upskill` or `uvx upskill --help`; `upskill generate "..." --from <trace>.md`; `upskill eval ./skills/<name>/ --model <model>`; local models via an OpenAI-compatible endpoint with `--eval-model` and `--eval-base-url`.
- Figures: GLM-4.7-Flash (Q4_0, local) 40% to 85%; kernel-builder skill generated with Sonnet 60% to 95%.
- Skills do not always help: no clear gain for Opus 4.5 and more tokens used; tests are simple input/output checks. Repo: [github.com/huggingface/upskill](https://github.com/huggingface/upskill)

## Review 2026-11-27
- Local models: the current README no longer shows an `--eval-base-url` flag. A local model is configured as a "generic" provider: set `GENERIC_BASE_URL` (for example `http://localhost:8080/v1`), then run `upskill eval ./skills/<name>/ -m generic.<model>`. `--eval-model` still exists on `upskill generate`. Install is shown as `uv pip install upskill` or `uvx upskill`. Source: [github.com/huggingface/upskill README](https://github.com/huggingface/upskill)
