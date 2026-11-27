---
title: TurboQuant, how Google compresses the LLM KV cache to 3 bits
summary: Explainer of why the KV cache eats GPU memory and how Google's TurboQuant (PolarQuant plus a random rotation) shrinks it to about 3 bits per number, roughly 5x less memory.
tags: [llm, kv-cache, quantization, turboquant, polarquant, inference, google]
source_url: https://www.instagram.com/reel/DXUqQ7LiRNP/
author: "@adam_rosler"
posted: 2026-04-20
use_when: running or serving a local LLM and running out of memory on long context; reading about inference optimisation or quantization; choosing KV-cache settings in llama.cpp or similar
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
Every token you send makes the model store a key vector and a value vector, the KV cache, and it grows with context length. Google's TurboQuant (ICLR 2026) squeezes that cache from 16 bits to about 3 bits per number, roughly 5x less memory, without fine-tuning or calibration data. The reel is a concept explainer, not a how-to.

## Key points
- **The problem:** each token stores a key and a value in full precision. At 32,000 tokens on Llama 70B the cache is about 17 GB per request, and it grows with every new token.
- **Quantizing the cache:** 8 bits works, 4 bits mostly works, 3 bits historically broke accuracy.
- **PolarQuant:** rewrite each vector in polar form (radius and angle). Because the angle distribution is known, you keep the radius and only a few bits of angle.
- **Johnson-Lindenstrauss random rotation:** handles the rest, collapsing the remaining part to sign bits.
- **Claimed result:** 3 bits per number instead of 16, about 5x less memory, no fine-tuning, no calibration data, drops into any transformer.

## Details
**Tools & links mentioned**
- Google TurboQuant (ICLR 2026), PolarQuant, Johnson-Lindenstrauss transform

**How to apply**
- Not a ready tool in the reel. If you run local models, look for KV-cache quantization support in your inference runtime before relying on 3-bit cache.

## Filled in from research
- Google Research published the TurboQuant blog in March 2026; the paper is "TurboQuant: Online Vector Quantization with Near-optimal Distortion Rate". It combines PolarQuant (rotation plus scalar quantization) with QJL, a 1-bit residual correction.
- Caveat on the headline: the paper abstract is more conservative than the reel, reporting quality neutrality at about 3.5 bits per channel and marginal degradation at 2.5 bits. Some independent reimplementations report that the QJL step can hurt at 3 bits (community benchmarks, not peer reviewed). Sources: [yage.ai summary](https://yage.ai/share/turboquant-kv-cache-3-bit-en-20260325.html), [OnlyTerp/turboquant implementation](https://github.com/OnlyTerp/turboquant), [mlx-lm issue](https://github.com/ml-explore/mlx-lm/issues/1060).
