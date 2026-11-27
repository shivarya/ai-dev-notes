---
title: Teaching a small open model a frontier model's job with synthetic data and a LoRA
summary: How a team fine-tunes Qwen with a LoRA on thousands of AI-generated, quality-filtered support cases so a small self-hosted model handles one job at frontier-model quality.
tags: [fine-tuning, lora, synthetic-data, distillation, qwen, self-hosting, customer-support]
source_url: https://www.instagram.com/reel/Dfr9eIkn8WY/
author: "@simonhoiberg"
posted: 2026-11-13
use_when: considering fine-tuning or self-hosting a small model; cutting API cost for a narrow repeated task; generating synthetic training data
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
A small model will never know everything a frontier model knows, but it only needs to be very good at the specific jobs you give it, and that can be taught. The creator's team has a frontier model work thousands of realistic support cases, keeps only those that meet their standard, and trains a small LoRA on Qwen with them. The result runs on their own hardware.

## Key points
- **Fine-tuning vs prompting:** a prompt is instructions the model reads every time and hopefully follows. Fine-tuning changes the model itself, so the behaviour is baked in.
- **Weights:** everything a model learned in training. Fine-tuning takes an already-trained model and teaches it something more specific, in your style.
- **LoRA:** you don't retrain the whole model. You train a small set of extra weights that sit on top; the base model stays unchanged. One base model can carry several LoRAs: one for writing, one for support, one for code.
- **The hard part is training data:** thousands of examples of a task with the correct result. Writing them by hand consistently is practically impossible.
- **Synthetic data pipeline:**
  1. Start from a handful of the best real cases, plus product docs and support rules.
  2. Have AI generate thousands of realistic tickets: angry customers, failed payments, people who barely explain the problem.
  3. For each ticket, the frontier model works the whole case, from the first search to the final reply.
  4. Throw out anything below standard; spot-check a sample by hand.
  5. Train the LoRA on what remains.
- **The framing:** "taking the intelligence we rent and baking it into a model we own".

## Details
**Tools & links mentioned**
- Base model: Qwen (the caption says "Qwen 3.8 27B"; teacher quality compared to "Opus 5.5")
- Technique: LoRA fine-tuning on synthetic data

**How to apply**
- Suits a narrow, repeated job with a clear quality bar (support replies, a house writing style, a specific coding task).
- Benefits claimed in the caption: no API bill, no rate limits, and no provider able to change terms.

Note: "Opus 5.5 quality" is the creator's claim for their one support task, with no benchmark shown. Training tooling, dataset size beyond "thousands", hardware and evaluation method are not specified. Check the teacher model provider's terms before using its outputs as training data.
