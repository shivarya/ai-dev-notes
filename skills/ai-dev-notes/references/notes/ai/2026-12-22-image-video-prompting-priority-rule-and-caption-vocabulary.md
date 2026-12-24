---
title: Two rules for prompting image and video models - put what matters first, and use the words real captions use
summary: Words at the start of an image or video prompt weigh more than those at the end, and models answer best to the vocabulary their training captions used, so "candid photo" or "shot on iPhone" gives more realism than "hyper-realistic".
tags: [prompting, image-generation, video-generation, midjourney, nano-banana, gpt-image, seedance, realism]
source_url: https://www.instagram.com/reel/DhQ2fL8hlK7/
author: "@buck.the.aikami"
posted: 2026-12-22
use_when: an AI image or video comes out looking fake, cheap or "AI"; writing prompts for Nano Banana, Midjourney, GPT Image or a video model; making thumbnails or b-roll with AI
accuracy: mostly-right
reviewed: 2026-12-24
---

## TL;DR
Day 17 of a creator's prompting series. Prompts work "in reverse": asking for "cinematic" looks cheap and begging for realism looks fake. Two fixes: order your prompt by priority, and use the words that real photos and clips are captioned with.

## Key points
1. **The priority rule.** Words at the start of a prompt carry more weight than words at the end. If the model ignores what matters most (say, the lighting), don't rewrite everything; move that part to the front.
2. **Prompting is a vocabulary game.** Models learned from millions of images and clips paired with captions. Using the words those captions used pulls out that exact look.
   - "Hyper-realistic" backfires: people write it under 3D renders and digital paintings, not under real photos, so you get a render.
   - "Shot on iPhone" or "candid photo" gets closer to a real photo, because that is how people describe actual photos.
3. **Go niche.** Stack keywords that rarely appear together to build a style that does not exist yet.
4. The same applies to video models.
5. The creator's analogy: it is like searching a giant archive. You find a photo by the words on its label, not by describing how good it is.

## Details
- Models named in the caption: Midjourney, Nano Banana Pro, GPT Image, Soul, Seedance 2.5.
- The creator says they have generated over 98,000 images and 8,600 videos; that is their claim.
- Note: both rules are rules of thumb. How much word order matters differs between models, and some newer models follow long natural-language prompts more evenly. Test on the model you use.

## Review 2026-12-24
- Priority rule: Midjourney's FAQ says earlier words have more influence, but a v8.1 prompting guide calls the edge "very slight" and a reordering experiment found minimal differences. Treat word order as a small lever; strong nouns and the right descriptive words matter more. [Midjourney v8.1 prompting guide](https://prompt-faqs.notion.site/Midjourney-Prompting-Guide-v8-1-282024c0a17e81589834d4888ed9d6dc), [Geeky Gadgets experiment](https://www.geeky-gadgets.com/midjourney-prompt-word-order-experimentation/)
- "Hyper-realistic" backfiring: community tests report the same thing for "photorealistic" (it can produce paintings, since real photos are not captioned that way); no official documentation says so.
