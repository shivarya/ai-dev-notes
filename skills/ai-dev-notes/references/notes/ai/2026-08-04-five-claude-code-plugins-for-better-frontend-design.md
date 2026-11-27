---
title: Five Claude Code skills for better front-end design (Taste Skill, Impeccable, Playwright CLI, Awesome Design, Image to 3JS)
summary: A list of five free tools that make Claude Code's front-end output less generic, from anti-slop skills to ready-made DESIGN.md files and browser-based design testing.
tags: [claude-code, frontend, design, skills, taste-skill, impeccable, playwright, design-md, threejs]
source_url: https://www.instagram.com/reel/Dblx-7rJUPG/
author: "@chase.h.ai"
posted: 2026-08-04
use_when: building or redesigning a website or app UI with Claude Code; Claude's UI output looks generic; testing forms or flows in a browser; wanting a design system to copy from a known site
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
Chase AI recommends five free tools for getting better front-end designs from Claude Code: Taste Skill, Impeccable, Playwright CLI, Awesome Design and Image to 3JS. The first two are general design skills, the third tests your UI, the fourth supplies design systems of existing sites, and the fifth turns a picture into a 3D scene built in code.

## Key points
1. **Taste Skill:** free open-source repo about defeating "AI slop"; says it has 70,000+ GitHub stars (figure as claimed in the reel) and several sub-skills that steer away from the generic UI Claude Code normally produces. The frame shows a README table of skills (for example `design-taste-frontend`, a v1 variant, a stricter `gpt-taste`, `image-to-code`, a redesign skill) with a "design dials" description.
2. **Impeccable:** similar general-purpose skill, but goes further: it also gives you a `design.md` file (based on the Google Stitch system) and a live editor in the browser, so you are not limited to the terminal or desktop app.
3. **Playwright CLI:** normally browser automation, but useful for design because it tests your UI. Example: a form you need to verify. Claude Code can drive it and spin up several browsers at once (he says 3, 4, 5, 10), invisible to you, to test everything.
4. **Awesome Design:** a curated list of `design.md` files based on sites that already exist. Pick e.g. Notion and you get its design system (colour palette, buttons, typography, spacing, components) as building blocks, not a one-to-one copy.
5. **Image to 3JS:** rebuilds an object or picture as a 3D model in the browser purely with code (Three.js). Demo: a bike photo turned into a 3D render.

All five are described as free.

## Details
**Tools & links mentioned**
- Taste Skill, Impeccable, Playwright CLI, Awesome Design, Image to 3JS (no URLs given in the reel)
- Google Stitch design system (as the basis of Impeccable's design.md)

**How to apply**
- For a new UI: install Taste Skill or Impeccable, and optionally drop a `DESIGN.md` from Awesome Design into the project root so Claude builds with a known system.
- Before shipping forms or flows: have Claude Code run Playwright against them.

Note: the creator withholds his workflows, skills and guides behind an "agent" comment; the only comment on the post is an unrelated tag.

## Filled in from research
- **Taste Skill:** the official repo is [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (MIT). Install per search summaries: `npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"`. Current default is v2 (experimental), which tunes three dials (VARIANCE, MOTION, DENSITY); `design-taste-frontend-v1` is the older version. Star counts differ widely between sources, and many results are forks, so use the official repo. See also [DEV write-up](https://dev.to/wonderlab/open-source-project-of-the-day-89-taste-skill-give-your-ai-agent-good-design-taste-10l0).
- **Impeccable:** by Paul Bakaus, Apache 2.0, repo [pbakaus/impeccable](https://github.com/pbakaus/impeccable), site impeccable.style. Install: `npx skills add pbakaus/impeccable` or as a plugin with `/plugin marketplace add pbakaus/impeccable`. `/impeccable init` writes PRODUCT.md and DESIGN.md; `/impeccable document` generates DESIGN.md from existing code. It has a browser "live mode" (described as alpha in one source). Source: [mirror of README](https://cdn.jsdelivr.net/npm/impeccable@2.3.2/README.repo.md), [Latent Space article](https://www.latent.space/p/skill-engineering-design).
- **Awesome Design:** this is [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md): DESIGN.md files derived from well-known brands' design systems (Notion, Stripe, Figma, Linear, Vercel and more). Usage: fetch the brand's file from `design-md/<brand>/DESIGN.md` and copy it into your project root as `DESIGN.md`. Counts of included sites vary between snapshots. Source: [summary on ossinsight](https://ossinsight.io/analyze/VoltAgent/awesome-design-md).
- **Image to 3JS:** no matching skill found in search, so name and source are unverified.

## Review 2026-11-27
- Taste Skill has been reorganised. [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) now holds only `design-taste-frontend`, and its install command is the same. The other skills moved:
  - `design-taste-frontend-v1`, `design-taste-frontend-v2-experimental`, `gpt-taste` and the other style variants are now in [Leonxlnx/taste-skill-classics](https://github.com/Leonxlnx/taste-skill-classics).
  - `image-to-code` is now in [Leonxlnx/imagegen-skills](https://github.com/Leonxlnx/imagegen-skills).
  - The redesign skill is now part of `design-taste-frontend`.
- Impeccable's main install is now `npx impeccable install` from the project root, then `/impeccable init`. The Claude Code plugin route has not changed: `/plugin marketplace add pbakaus/impeccable`, then install it from `/plugin`. Live mode is `/impeccable live`.
- Note: in live mode, Apply can launch `claude` or `codex` with permissions bypassed. To keep it in your chat session, set `IMPECCABLE_LIVE_COPY_AGENT=chat`. Source: [pbakaus/impeccable README](https://github.com/pbakaus/impeccable)
- Gap filled: Playwright CLI is [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli). Install it with `npm install -g @playwright/cli@latest`, then run `playwright-cli install --skills` so Claude Code can use it.
- The Awesome Design file path `design-md/<brand>/DESIGN.md` is confirmed. Source: [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)
