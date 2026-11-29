---
title: Golden-ratio scale for UI spacing, layout split and type sizes (1.618)
summary: Use one ratio, 1.618, to derive spacing steps (8, 13, 21, 34), a 61.8/38.2 layout split and a type scale (16, 26, 42, 68); a reasonable rule of thumb, though the reel's claims about big brands are doubtful.
tags: [ui-design, golden-ratio, spacing, typography, type-scale, layout, design-tokens, frontend]
source_url: https://www.instagram.com/reel/Df-drL4jt7Z/
author: "@designmotionhq"
posted: 2026-11-20
use_when: setting up spacing and font-size tokens for a new site or app; an AI-built layout has random padding; choosing a content/sidebar split for a dashboard
accuracy: mostly-right
reviewed: 2026-11-29
---

## TL;DR
The reel suggests deriving a whole layout from the golden ratio, 1.618: multiply a base spacing of 8px to get 13, 21 and 34; split screens 61.8% content to 38.2% actions; and step type sizes by 1.618 (16, 26, 42, 68). Its claims that the brain is "wired" for the ratio and that Stripe, Linear and Airbnb use "this exact scale" are not supported.

## Key points
- **Spacing:** start at 8px and multiply by 1.618 → 13, 21, 34. "Random padding becomes rhythm."
- **Layout:** split at 61.8 / 38.2, content on the large side and actions on the small side (shown as a dashboard with a sidebar).
- **Type scale:** body 16px, subheading 26px, heading 42px, display 68px; each step × 1.618.
- Claims made: the ratio appears in seashells, galaxies and the Mona Lisa; Apple product pages and Stripe, Linear and Airbnb use it.

## Details
**How to apply**
- As design tokens: `--space-1: 8px; --space-2: 13px; --space-3: 21px; --space-4: 34px;` and `--text-body: 16px; --text-sub: 26px; --text-h: 42px; --text-display: 68px;`.
- Give these tokens to Claude when it builds a page, so spacing and sizes come from one scale.

Note: a 1.618 type scale is steep for dense app screens; many design systems use smaller ratios (about 1.2 to 1.33). The brand claims are the creator's and were not checked, and the "brain is wired to find it beautiful" claim is contested. The "UX Engine" product in the caption is the creator's own promotion.

## Filled in from research
- The comments add nothing (jokes only).
- The numbers in the reel are internally consistent: 8 × 1.618 ≈ 13, 13 × 1.618 ≈ 21, 21 × 1.618 ≈ 34 (Fibonacci numbers), and 16 × 1.618 ≈ 26, then 42 and 68.
