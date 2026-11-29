---
title: Pill-button CSS that keeps the icon concentric and the text padding optically even (Ariakit)
summary: Shows why the usual pill button looks off (icon not centred in the round end, curve eating the text's padding) and the CSS that fixes both, using lh and cap units and an r × (1 − π/4) correction.
tags: [css, ui-design, buttons, frontend, design-details, ariakit]
source_url: https://www.instagram.com/reel/DgQdaYhCFeA/
author: "@ariakitjs"
posted: 2026-11-27
use_when: styling pill or rounded buttons with an icon; a button's icon looks off-centre or its text looks too close to the edge; reviewing button CSS that Claude or another AI wrote; building a design system's button component
accuracy: verified
reviewed: 2026-11-29
---

## TL;DR
Ariakit shows that the common pill button (half an em of padding top and bottom, one em on the sides, `border-radius: 999px`) has two optical problems: an icon at the round end is not centred in the curve, and the curve cuts away space so the text looks closer to the edge than its padding. A negative margin fixes the icon; adding a strip worth r × (1 − π/4) to the text end fixes the spacing, as long as you use the real radius rather than 999px.

## Key points
- **Problem 1, the icon:** with equal padding, an icon in the round end sits off-centre. A negative margin pulls it into the padding so it becomes concentric with the curve (same space all around: 8px in the demo).
- **Problem 2, the text:** the curve removes the two corners at the end, so the text's 16px of padding reads as about 12px.
- **The correction:** spread the area the curve removes over the button's height and it works out to r × (1 − π/4) of the radius. For a full pill the radius is half the height. In the demo that is 4px, so the end padding becomes 20px and reads as 16.
- **Use the real radius:** with `999px` as the radius the maths breaks; compute the actual pill radius instead. Because it is maths, it stays right when you change padding or radius.
- **Icon on either side:** margins written for start and end break when the icon moves to the other end. The fix is for each child to name its own edge space and then two rules apply it to the first child and the last child, so the button works with the icon at either end, with no icon, or as an icon-only button.

## Details
**CSS shown on screen** (the reel's working version before the first/last-child step):
```css
button {
  --py: 0.5em;
  --px: 1em;
  --pill: calc(var(--py) + 0.5lh);
  --r: var(--pill);
  padding: var(--py) var(--px);
  gap: max(var(--py), var(--px) - (1lh - 1cap) / 2);
  border-radius: var(--r);
}
.icon {
  width: 1lh;
  height: 1lh;
  --edge: calc(var(--py) - var(--px));
}
```
- `--pill` is the true radius: vertical padding plus half a line height.
- `--edge` on the icon is the (negative) margin that pulls it into the side padding.
- The first-child/last-child rules and the exact text-strip declaration are described in the voice-over but not shown in full.

**How to apply**
- When an AI writes a pill button with `border-radius: 999px` and equal padding, ask it to compute the radius from padding and line height, pull the icon in with a negative margin, and add r × (1 − π/4) to the text end.

## Filled in from research
- No written Ariakit article for this demo was found; the general concentric-radius rule (outer radius = inner radius + padding) is covered in [Cloud Four's "Jagged little pill" post on rounded buttons](https://cloudfour.com/thinks/jagged-little-pill-issues-with-rounded-buttons/).
- The `lh` and `cap` CSS units used here are relative to the line height and the cap height of the font.
