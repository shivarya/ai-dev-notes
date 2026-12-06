---
title: Turning 13,000 personal photos into a 3D force graph with local image processing and an LLM
summary: A creator shows a local, offline project that processes a photo library with a YOLOE detection model plus LLM-extracted metadata and displays it as a 3D force graph of connected photos, and urges learners to practise this on weekends.
tags: [image-processing, llm, yolo, 3d-force-graph, local-ai, python, side-project]
source_url: https://www.instagram.com/reel/DQdYBrlE_1A/
author: "@anurag_atulya"
posted: 2025-10-31
language: hi
use_when: building a personal photo or memory search tool; learning image processing together with LLMs; looking for a weekend Python project; visualising linked data as a graph
accuracy: mostly-right
reviewed: 2026-12-06
---

## TL;DR
The creator processed about 13,000 photos from his iCloud library locally, then shows them as nodes in a 3D force graph where each node is a photo and links show connections (for example, which person appears most). The lesson: learn image processing and LLMs together, run everything locally, and build from open source.

## Key points
- Idea: replace the dots in a 3D force graph with photos, so clusters and connections in a memory library become visible, in 3D.
- Pipeline: download photos (iCloud or Google), run image processing on them, extract metadata with an LLM, and link images by the semantic data between them.
- Model named: YOLOE ("4020 classes" as translated) for detecting what is in each photo.
- Everything is meant to run locally, "nothing on the internet".
- Source code is on GitHub; the screen shows a project site called "EYE" ("Preserve memories. Have intelligent conversations"), labelled open source, AI-powered and privacy-first, with a "View on GitHub" button.
- Advice: if you know Python, you can build on his open source project; if not, ask a coder friend to teach you over the weekend.
- Side note in the caption: silicone mould making as a side hustle (a mould costs 100-200 rupees, sells for about 1000; 5-10K per month claimed), with a YouTube video promised.

## Details
**Tools & links mentioned**
- YOLOE (object detection and segmentation model)
- An LLM for metadata extraction (not named)
- A 3D force graph visualisation (library not named)
- The creator's "EYE" project on GitHub (URL not given in the reel)

**How to apply**
1. Gather your photo library locally.
2. Run a detection model and an LLM to produce tags and descriptions per photo.
3. Store images as nodes and shared metadata as edges, then render with a 3D force-graph library.

## Filled in from research
- YOLOE is a real model from Tsinghua University; code and models at [THU-MIG/yoloe](https://github.com/THU-MIG/yoloe), paper at [arXiv 2503.07465](https://arxiv.org/abs/2503.07465). It does open-vocabulary detection and segmentation with text, visual or no prompts.
- The creator's own "EYE" repo was not found in two searches; check his GitHub profile (the reel gives the handle anurag_atulya on Instagram) or his YouTube channel. The side-hustle figures are the creator's own claim.

## Review 2026-12-06
- Repos found: https://github.com/eight-atulya/eye and YOLOE at https://github.com/THU-MIG/yoloe (paper https://arxiv.org/abs/2503.07465). Correction: `eye` is a TypeScript project with Light/Heavy/God modes, not a ready-made Python YOLOE plus 3D-graph script.
