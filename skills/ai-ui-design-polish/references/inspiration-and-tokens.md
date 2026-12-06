# UI Design Inspiration, Styles, Colour, and Token Reference

## Contents
- [1. Visual style vocabulary](#1-visual-style-vocabulary)
- [2. Colour and hierarchy rules](#2-colour-and-hierarchy-rules)
- [3. Golden-ratio (1.618) starter tokens](#3-golden-ratio-1618-starter-tokens)
- [4. Curated inspiration and asset sites](#4-curated-inspiration-and-asset-sites)

---

## 1. Visual style vocabulary

Use exact style terms in prompts or design briefs instead of vague requests like "make it modern":

| Style | Defining visual traits |
|---|---|
| **Glassmorphism** | Translucent, frosted-glass panels layered over a background (`backdrop-filter: blur`); distinct from Liquid Glass. |
| **Liquid Glass** | Apple's June 2025 material across iOS/macOS: physical depth, light reflection, and refraction like water sitting on the interface. |
| **Skeuomorphism** | Real-world surface textures and near-photorealistic tactile controls. |
| **Neo-brutalism** | Hard edges, thick borders, high-contrast bold colours, zero softness. |
| **Claymorphism** | Soft rounded geometry, puffy inner/outer shadows, 3D-toy depth. |
| **Minimalism** | Generous whitespace, restrained typography, zero decorative clutter. |

---

## 2. Colour and hierarchy rules

1. **Grayscale first:** Build the entire screen layout in white, black, and shades of grey first. Verify hierarchy, alignment, and contrast before introducing hue.
2. **60-30-10 split:** Allocate roughly **60%** primary neutral (light or dark surface background), **30%** secondary neutral (cards, borders, muted panels), and **10%** accent/call-to-action colour.
3. **One brand colour:** Start with a single accent colour reserved strictly for primary actions (main CTA buttons, active focus states) rather than building a multi-colour palette up front.

---

## 3. Golden-ratio (1.618) starter tokens

A mathematical progression derived from `1.618` (Fibonacci-adjacent spacing and scale) gives an opinionated baseline when AI layouts suffer from arbitrary padding:

```css
:root {
  /* Spacing (base 8px * 1.618) */
  --space-1: 8px;
  --space-2: 13px;
  --space-3: 21px;
  --space-4: 34px;

  /* Type scale (base 16px * 1.618) */
  --text-body: 16px;
  --text-sub: 26px;
  --text-h: 42px;
  --text-display: 68px;
}
```

- **Layout split:** `61.8%` primary content area / `38.2%` sidebar or action panel.
- **When to adjust:** `1.618` type jumps are steep for dense SaaS dashboards; many production design systems prefer tighter type ratios (`1.2`–`1.33`) and a `4px`/`8px` spacing grid.

---

## 4. Curated inspiration and asset sites

Pick concrete references (screenshots, font pairings, components, or copied prompts) before asking an agent to generate UI.

### Components & React building blocks
- **21st.dev** ([21st.dev](https://21st.dev)) — animated React/Tailwind components with copy-as-prompt support.
- **Originkit** ([originkit.dev](https://www.originkit.dev)) — free animated UI component library for React, Framer, and coding agents.
- **Spell UI** ([spell.sh](https://spell.sh)) — refined React components and interaction patterns for design engineers.

### Text & motion vocabulary
- **UI Terms (Animations)** ([uiterms.pages.dev/animations/](https://uiterms.pages.dev/animations/)) — visual dictionary of UI motion terms.
- **Emil Kowalski `animation-vocabulary`** ([github.com/emilkowalski/skills](https://github.com/emilkowalski/skills)) — agent skill mapping informal motion descriptions to exact engineering terms.
- Neither of these is confirmed to be the "animation dictionary" the source video named; two other text-animation sites it mentioned (heard as "kawaii text animation" and "kinetics") could not be identified.

### Fonts
- **Fontshare** ([fontshare.com](https://www.fontshare.com)) — free quality display and body font families.
- **Fonts In Use** ([fontsinuse.com](https://fontsinuse.com)) — real-world typography pairings in context.
- **Fontesk** ([fontesk.com](https://fontesk.com)) — curated free fonts directory.

### 3D & scroll-driven sites
- **Scrolltide** ([scrolltide.co](https://www.scrolltide.co)) — scroll-driven templates and structured AI prompts (free tier + paid plans).
- **GetLayers** ([getlayers.ai](https://www.getlayers.ai)) — landing page sections, 3D scenes, and AI prompts.
- **MotionSites** ([motionsites.ai](https://motionsites.ai)) — 3D templates, video backgrounds, and scroll-animated site prompts.

### Colours & backgrounds
- **Coolors** ([coolors.co](https://coolors.co)) & **Pinterest** ([pinterest.com](https://www.pinterest.com)) — palette and moodboard curation.
- **Backgrounds Supply** ([backgrounds.supply](https://backgrounds.supply)) — 4K gradients, loops, and hero backgrounds.
- **Gradient Lab** ([gradientlab.co](https://gradientlab.co)) — animated gradient generator.
- **Super Visuals** — a backgrounds library named in the video (search Figma Community for it; no official URL confirmed).

### Sections, details & general inspiration
- **Unsection** ([unsection.com](https://unsection.com)) — inspiration indexed by individual page section (heroes, pricing, footers).
- **Details.so** ([details.so](https://details.so)) — micro-interactions, cursor behaviours, and transition breakdowns.
- **Supahero** ([supahero.io](https://supahero.io)) — curated hero-section gallery.
- **Awwwards** ([awwwards.com](https://www.awwwards.com)) — award-level web showcases. (The video also named "Curator.Design"; that domain now redirects elsewhere, so it is omitted.)

### UI sound effects
- **UI SFX** ([uisfx.com](https://uisfx.com)) — open-source UI sound library (MIT runtime, CC0 sounds) with an npm package, `uisfx`.
- **Bencho** ([bencho.dev](https://bencho.dev)) — interactive React components and micro-interactions, including sounds; free and paid plans. Matched to the video by name only.
