---
title: Hub - AI-built web design (skills, references, components)
summary: Compares the saved design skills, DESIGN.md sources, component libraries and inspiration sites for making Claude-built websites look designed rather than generic.
tags: [hub, web-design, frontend, claude-code, skills, ui-components, design-md]
use_when: building a website, landing page or app UI with Claude Code; the AI-built UI looks generic; choosing design skills, components or references
updated: 2026-11-29
---
## Start here

Four different creators converge on the same stack: **Impeccable + Taste** (anti-slop design skills), **Emil Kowalski's** skills for motion and polish, **Playwright** so Claude screenshots and checks its own pages, and **Figma MCP** when a Figma design exists. Start with a **DESIGN.md** from getdesign.md for the look ([getdesign.md, ready-made DESIGN.md files to clone any website's look with a coding agent](../notes/ai/2026-04-15-getdesign-md-design-md-files-for-cloning-website-ui.md)), install Impeccable and Taste ([Five front-end design skills for Claude Code (Impeccable, Taste, Unslop, Design Extract, Playwright)](../notes/ai/2026-11-05-five-frontend-design-skills-impeccable-taste-unslop-design-extract-playwright.md)), and feed references from the inspiration-site list ([Website inspiration sites to feed AI site builds (components, fonts, scroll, colours, backgrounds, sounds)](../notes/ai/2026-11-21-website-design-inspiration-sites-for-ai-builds.md)). Use React Bits or 21st.dev for ready animated components.

## Compared

The accuracy column comes from each note's review.

**Skills and setups**

| Item | What it's for | Accuracy | Note |
|---|---|---|---|
| Impeccable, Taste, Unslop, Design Extract, Playwright | ranked five-skill set (Chase AI) | mostly-right | [note](../notes/ai/2026-11-05-five-frontend-design-skills-impeccable-taste-unslop-design-extract-playwright.md) |
| Emil Kowalski, Impeccable, Taste, Figma MCP, Playwright | four-step design-build-test setup (Nate Herk) | mostly-right | [note](../notes/ai/2026-09-11-claude-website-design-setup-emil-kowalski-impeccable-taste-figma-playwright.md) |
| Same stack as above | skit version of the same recommendation | mostly-right | [note](../notes/ai/2026-10-19-three-design-skills-plus-figma-mcp-and-playwright-for-pro-websites.md) |
| Taste, Impeccable, Playwright CLI, Awesome Design | earlier five-skill list | mostly-right | [note](../notes/ai/2026-08-04-five-claude-code-plugins-for-better-frontend-design.md) |
| Unslop | before/after anti-slop redesign | verified | [note](../notes/ai/2026-10-29-ai-slop-to-senior-designer-ui-trend-and-unslop-skill.md) |
| Figma Implement Design skill | build from real Figma layout data | mostly-right | [note](../notes/learning/2026-03-22-figma-implement-design-skill-claude-code.md) |
| Modern Web Guidance | avoid outdated web code (Claude Code, Codex, Copilot) | mostly-right | [note](../notes/ai/2026-11-14-modern-web-guidance-skill-for-ai-coding.md) |

**Look and references**

| Item | What it's for | Accuracy | Note |
|---|---|---|---|
| getdesign.md | DESIGN.md files cloned from known sites | verified | [note](../notes/ai/2026-04-15-getdesign-md-design-md-files-for-cloning-website-ui.md) |
| DESIGN.md + HTML reference + skills | keep every output on brand | verified | [note](../notes/ai/2026-06-13-design-md-keep-ai-built-ui-on-brand.md) |
| ~25 inspiration sites | fonts, colours, components, backgrounds | verified | [note](../notes/ai/2026-11-21-website-design-inspiration-sites-for-ai-builds.md) |
| Replit Design + Mobbin | real app screens as references | verified | [note](../notes/ai/2026-08-11-replit-design-with-mobbin-inspiration.md) |
| UI style cheat sheet | glassmorphism to liquid glass | verified | [note](../notes/learning/2026-01-25-five-ui-design-styles-glassmorphism-liquid-glass.md) |
| Colour basics | grayscale first, 60-30-10, one brand colour | verified | [note](../notes/learning/2026-02-13-ui-colour-grayscale-60-30-10-one-brand-colour.md) |
| Golden-ratio scale | spacing 8/13/21/34, 61.8/38.2 split, type 16/26/42/68 | mostly-right | [note](../notes/ai/2026-11-20-golden-ratio-spacing-layout-and-type-scale-for-ui.md) |
| Pill-button CSS | concentric icon, optically even text padding | verified | [note](../notes/learning/2026-11-27-pill-button-css-concentric-icon-and-optical-padding.md) |

**Before launch**

| Item | What it's for | Accuracy | Note |
|---|---|---|---|
| 20-item launch checklist + prompt | legal pages, SEO tags, images, 404, forms, analytics | verified | [note](../notes/ai/2026-11-26-twenty-item-website-launch-checklist-with-claude-code-prompt.md) |
| Five security documents | input/secrets, login, data rules, threat map, launch proof | verified | [note](../notes/ai/2026-11-25-five-security-documents-before-vibe-coding-an-app.md) |
| Three things after buying a domain | app subdomain, email auth, sitemap | verified | [note](../notes/ai/2026-10-22-three-things-to-set-up-after-buying-a-domain.md) |

**Component libraries**

| Item | What it's for | Accuracy | Note |
|---|---|---|---|
| React Bits | animated React components, copyable code | verified | [note](../notes/learning/2025-06-03-react-bits-animated-react-components-with-copyable-code.md) |
| 21st.dev | components with the prompt that made them | verified | [note](../notes/learning/2025-11-23-21st-dev-copy-prompt-animated-website-components.md) |

## Overlaps and conflicts

- The 09-11 and 10-19 notes recommend the identical stack from different creators; read 09-11 (four steps) and skip 10-19.
- The 08-04 and 11-05 lists overlap on Taste, Impeccable and Playwright; 11-05 is newer and ranks them.
- getdesign.md and the DESIGN.md note are two sources for the same idea; getdesign.md is the concrete library.
- The golden-ratio type scale (x1.618 per step) is much steeper than the 1.2-1.33 ratios most app design systems use; its spacing steps are the more practical part.
- The launch checklist and the five security documents complement each other: one covers polish and SEO, the other security.

## Open gaps

- Which "Design Extract" skill Chase AI uses is unclear.
- The creators' "full setup" docs are DM-only.
- The pill-button reel does not show its final first-child/last-child CSS in full.
