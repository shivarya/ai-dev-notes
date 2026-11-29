---
title: Karpathy's four ways to get clearer explanations from an LLM - ASD-STE100 English, diagrams, HTML pages, explainer videos
summary: Ask the model to write in ASD-STE100 Simplified Technical English (the aerospace manual standard), or to answer with a diagram, an interactive HTML page or a custom explainer video, instead of long prose.
tags: [prompting, karpathy, explanations, diagrams, html, learning, llm-output]
source_url: https://www.instagram.com/reel/DgDAH0MoJtj/
author: "@forcceee_"
posted: 2026-11-22
use_when: an AI explanation is long, vague or hard to follow; learning a new technical topic with an LLM; wanting a calculator or visual to understand numbers (SIP, loans, compounding); asking Claude to explain code or a design
accuracy: mostly-right
reviewed: 2026-11-29
---

## TL;DR
The reel presents four tricks it credits to Andrej Karpathy for making LLM output easier to understand: ask for answers in ASD-STE100 (the controlled English used in aerospace maintenance manuals), ask for a diagram, ask for an HTML page (interactive tools), and ask for a custom explainer video. Karpathy's broader point: let the model do the legwork, and ask for big, throwaway, custom outputs that used to be too expensive to make.

## Key points
1. **Writing:** "explain using ASD-STE100". The creator says it gives clear, readable answers with a natural tone rather than robotic strictness.
2. **Diagrams:** ask the LLM for a diagram; it is easier to take in than text.
3. **Web pages:** ask for HTML. Example: "an SIP calculator showing compounding year by year" gives a working page with sliders and animations.
4. **Explainer videos:** example prompt: create a "3Blue1Brown style" video explainer on a topic, using an ElevenLabs API key for the voice.
- **The idea behind it:** with abundant intelligence and code, humans move to oversight; ask for large custom software you would not have built before.

## Details
**Prompts quoted in the reel**
- "Explain [topic] using ASD-STE100."
- "Create an SIP calculator showing compounding year by year" (as HTML).
- "Create a 3Blue1Brown style video explainer on [topic]" (with an ElevenLabs key for audio).

## Filled in from research
- Secondary write-ups trace this to a Karpathy post on X in early October 2026 describing a ladder from controlled English to diagrams, HTML and video ([Search Engine Journal](https://searchenginejournal.com/karpathy-llm-aircraft-manual-writing/591813), [explainx.ai](https://explainx.ai/blog/karpathy-understand-llm-outputs-ste100-diagrams-html-video-2026), [justbeingresourceful.com](https://justbeingresourceful.com/2026/10/19/andrej-karpathys-4-rung-ladder-for-understanding-ai-output-asd-ste100-diagrams-html-video/)).
- Several write-ups say he usually asks for a looser version, about "80% of the way to ASD-STE100", because the full standard is very strict. One informal test found the full standard dropped more code-specific facts than the looser version.
- ASD-STE100 is a controlled-language specification for aerospace maintenance documentation (short sentences, one instruction per sentence, an approved vocabulary). Its own guidance warns that AI text can look compliant without following the rules.
- Related: [Ask for HTML instead of markdown when reviewing AI output](2026-05-17-html-instead-of-markdown-for-reviewing-ai-output.md), and Karpathy's coding principles in [Andrej Karpathy's four coding principles as a Claude Code skill](2026-06-06-andrej-karpathy-skills-claude-md-four-principles.md).
