---
title: Installing Ollama to run open-source LLMs locally
summary: Step one of a local-AI setup: install Ollama, run a model such as Gemma 3 from the terminal, list installed models, and pull models from Hugging Face by URL; Open WebUI is mentioned as the next step.
tags: [ollama, local-llm, gemma-3, open-webui, hugging-face, rag]
source_url: https://www.instagram.com/reel/DJM4x16uQMY/
author: "@edhonour"
posted: 2025-05-03
use_when: setting up a local LLM; wanting private/offline AI without sending data to the internet; experimenting with open-source models or building APIs on them
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
The creator walks through installing Ollama (shown on macOS) and running Gemma 3 locally. The model answers within a second after the first download, runs without the internet, and does not share your data. He says Open WebUI is the next tool to install, in a follow-up.

## Key points
- Go to ollama.com. "Download" auto-detects your OS; he downloads the Mac zip, unzips and installs it.
- The site's "Models" page lists models you can download and run locally for research or to build APIs.
- In a terminal: `ollama run gemma3` (he says "gamma three") starts the model and downloads it on first use. The first download can take about 5 to 10 minutes depending on connection speed.
- Test prompt used: how to cook a strip steak; the answer begins within about a second.
- `ollama list` shows installed models. Some in his list came from Hugging Face, which you can run by giving the full URL.
- Next step (not covered): Open WebUI, which he says does retrieval-augmented generation (RAG) pretty well out of the box and has extended APIs.

## Details
**Tools & links mentioned**
- Ollama (https://ollama.com)
- Gemma 3 model
- Open WebUI (to be covered in a later reel)
- Hugging Face (source of extra models)

**How to apply**
1. Install Ollama from ollama.com.
2. Run `ollama run gemma3` in a terminal and wait for the first download.
3. Use `ollama list` to see what you have.

Note: the exact model tag/size, hardware requirements and the Hugging Face command syntax are not given in the reel. Model size matters on a small GPU; check the model's page on ollama.com before pulling.
