---
name: ai-ui-design-polish
description: Makes AI-generated web and mobile UIs look designed rather than generic, using anti-slop design skills (Impeccable, Taste Skill, Unslop, Emil Kowalski's motion skills, designlang/design-extract), prompt-to-prototype tools (Claude Design, Google Stitch, Replit Design with Mobbin, AppAlchemy), visual fundamentals (grayscale-first, 60-30-10 colour, one brand colour, spacing and type scales, named UI styles) and curated inspiration sites, then checks the result in a real browser with Playwright. Use when the user says the UI "looks AI-generated", "looks generic", "de-slop this page", "make it look like a senior designer did it", asks which frontend design skill to install, wants better animations or hierarchy, or needs fonts, palettes, components or inspiration before a site build. For building from a Figma file or a DESIGN.md, see design-system-figma; for rendering strategy and performance budgets, see frontend-architecture; for logged-in browser or mobile-device QA, see browser-mobile-qa.
---

# AI UI Design and Polish Workflow

Default AI-generated interfaces suffer from "AI slop": purple-blue gradients, glowing cards, emoji bullets, arbitrary padding, and stiff transitions. Replace vague prompts with concrete references, specialized anti-slop and motion skills, disciplined layout/colour rules, and real browser verification.

## When to use / when not to

**Use when:**
- Setting up Claude Code to design, build, or refactor a website, dashboard, or app UI.
- An existing AI-built interface looks generic, cluttered, or poorly animated.
- Rapidly mocking up screens or picking concrete visual references before coding.

**Do not use when:**
- Implementing a Figma file via Figma MCP or adopting a `DESIGN.md` from `awesome-design-md` / `aura.build` — see `design-system-figma`.
- Auditing rendering strategy, JS bundle budgets, or Core Web Vitals — see `frontend-architecture`.

## Step 1: Start from concrete references or prototypes

Agents produce stronger UI when given concrete visual anchors rather than abstract adjectives.

1. **Pick concrete inspiration:** Choose a named visual style (e.g., minimalism, neo-brutalism, glassmorphism, liquid glass) and pull specific component, font, section, or background references from [inspiration-and-tokens.md](references/inspiration-and-tokens.md).
2. **Or generate an interactive mockup first** when exploring layout direction:
   - **Claude Design** (Anthropic Labs): describe the app or redesign, refine via comments, sliders, and chat, then export to Canva, PDF, PPTX, standalone HTML, or a Claude Code handoff bundle.
   - **Replit Design + Mobbin**: open Replit Design's **Inspiration** tab (curated by Mobbin), place a real product flow screenshot alongside a screenshot of your own UI as static references, and prompt to build the next screen in your app's styling.
   - **Google Stitch** (Google Labs, `stitch.withgoogle.com`): describe a screen or upload a wireframe or screenshot and get design variants, then export HTML/CSS (Tailwind), a `DESIGN.md` of tokens or a Figma file, or hand off to the coding agent via Stitch's MCP server. Prompt with the style and content, e.g. "clean fintech dashboard, dark mode, one green accent".
   - **AppAlchemy Designer** (`design.appalchemy.ai`): prompt mobile app screen sets (e.g., nutrition or health flows), refine in chat, and export mockups.

## Step 2: Install anti-slop, animation, or extraction skills

Pick the skill(s) matching your gap rather than installing everything blindly.

Before installing, check the official repo or docs and get the user's OK.

```bash
# 1. Impeccable (design commands, slop detector, PRODUCT.md/DESIGN.md, live mode)
npx impeccable install          # run from the project root
# Or as a Claude Code plugin: /plugin marketplace add pbakaus/impeccable, then install it from /plugin
# Initialize in project: /impeccable init   |   Scan existing UI: npx impeccable detect src/

# 2. Taste Skill (opinionated art direction for marketing and company sites)
npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"
# Or in Claude Code: /plugin marketplace add Leonxlnx/taste-skill, then /plugin install taste-skill@taste-skill

# 3. Emil Kowalski's design-engineering and motion skills (emil-design-eng, animate, review-animations, animation-vocabulary, ...)
npx skills@latest add emilkowalski/skills

# 4. Unslop (multi-pass senior-designer refactor: spacing, colour, type, layout, motion)
claude plugin install unslop --marketplace heydamir/unslop
# Then start a new session or run /reload-plugins, and invoke: /unslop <target>

# 5. designlang / design-extract (extract tokens and a design doc from a live URL; Node 20+)
npx skills add Manavarya09/design-extract
# Direct CLI run: npx designlang https://example.com --depth 3 --screenshots --dark
```

- **Impeccable live mode:** `/impeccable live` edits a local checkout. As of 2026-12-06 its Apply button sends staged edits only to the chat session running live mode; `IMPECCABLE_LIVE_COPY_AGENT=off` turns Apply off. (Older versions could launch an agent CLI with permissions bypassed, so update before using it.)

## Step 3: Enforce colour, spacing, and motion discipline

Before polishing details, check these baseline rules (full tokens, six UI styles and the site directory in [inspiration-and-tokens.md](references/inspiration-and-tokens.md)):

1. **Grayscale first:** Lay out typography, spacing, and hierarchy in white, black, and grey before adding colour.
2. **60-30-10 with one brand colour:** Use 60% primary neutral, 30% secondary neutral, and 10% accent colour reserved strictly for primary CTAs.
3. **Consistent scale:** Apply either a standard `4px`/`8px` grid (with `1.2`–`1.33` type ratios for dense apps) or the starter `1.618` tokens (`8/13/21/34px` spacing, `61.8%/38.2%` split, `16/26/42/68px` type) in `references/inspiration-and-tokens.md`.
4. **Motion:** Do not guess durations and easing. Run Emil Kowalski's `animate` skill to build a motion, `review-animations` to audit existing ones, and `animation-vocabulary` when you cannot name the effect you want.

## Step 4: Verify live output in headless browsers

Never judge responsive layout, forms, or states from code alone—run Playwright against the dev server and fix issues before finishing.

Before installing, check the official repo or docs and get the user's OK.

```bash
# Option A: Playwright CLI (recommended — concise commands save agent context tokens)
npm install -g @playwright/cli@latest
playwright-cli install --skills
# Example run: playwright-cli open http://localhost:3000 && playwright-cli snapshot

# Option B: Playwright MCP server
claude mcp add playwright npx @playwright/mcp@latest
```

## Options compared

| Tool | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| **Impeccable** | Design commands (`/impeccable polish`, `audit`, `critique`, `init`), live mode, offline slop scan | All-round design vocabulary plus a hook that scans edited UI files | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) |
| **Taste Skill** | Opinionated art direction for company and marketing sites (`design-taste-frontend`) | Marketing sites needing stronger creative direction | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| **Emil Kowalski skills** | Component craft and physics-based UI animation rules (`emil-design-eng`, `animate`) | Auditing or building micro-interactions and motion | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| **Unslop** | Multi-pass UI cleanup fixing gradients, glows, spacing, copy, type, and layout | Refactoring an existing AI-slop dashboard or screen | [heydamir/unslop](https://github.com/heydamir/unslop) |
| **designlang (`design-extract`)** | Extracts tokens, Tailwind/shadcn themes and a design-language doc from a live URL | Bootstrapping tokens from a live reference site (Node 20+) | [Manavarya09/design-extract](https://github.com/Manavarya09/design-extract) |
| **Playwright CLI vs MCP** | Automated browser screenshots, snapshots, and form/flow testing | Prefer CLI for lower token overhead; MCP if tool-schema mode is preferred | [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) / [playwright-mcp](https://github.com/microsoft/playwright-mcp) |
| **Claude Design / Google Stitch / Replit / AppAlchemy** | Prompt-to-prototype UI tools (Stitch also takes wireframes and exports HTML/Tailwind, DESIGN.md or Figma; Replit pairs with Mobbin; AppAlchemy targets mobile) | Rapid visual exploration before writing production code | [Claude Design](https://www.anthropic.com/news/claude-design-anthropic-labs) / [Google Stitch](https://stitch.withgoogle.com) / [Replit Docs](https://docs.replit.com/design/add-templates-and-inspiration) / [AppAlchemy](https://design.appalchemy.ai) |

## Caveats

- As of 2026-12-06, `Leonxlnx/taste-skill` holds only `design-taste-frontend`; legacy variants (`v1`, `v2-experimental`, `gpt-taste`) moved to `Leonxlnx/taste-skill-classics`, and `image-to-code` moved to `Leonxlnx/imagegen-skills`.
- As of 2026-12-06, `heydamir/unslop` is licensed under CC BY 4.0 (requires credit and link back) and asks before each paid image generation; Playwright/Chromium and `ffmpeg` are optional dependencies. Older Claude Code versions without `--marketplace`: `claude plugin marketplace add heydamir/unslop`, then `claude plugin install unslop@heydamir`.
- As of 2026-12-06 the Taste Skill README no longer documents the VARIANCE/MOTION/DENSITY dials some videos describe; its current skill is driven by a page-kind setting instead.
- `sarveshsea/design-skills` (`design-extract`) redirected to `memi-design/design-skills`; `Manavarya09/design-extract` is the most active verified `design-extract` candidate as of 2026-12-06 (`arvindrk/extract-design-system` is another option).
- An "Image to 3JS" skill mentioned in one video could not be verified and is omitted; creator DM-only setup bundles (`AGENT`, `DIE`, inspiration PDF) are not published.
- As of 2026-12-06, Claude Design is a research preview for Pro/Max/Team/Enterprise (launched April 2026 on Opus 4.7; active model may differ). Replit Design's Mobbin plan tiers are not published on its public docs pages. `appalchemy.ai` pivoted to AppAlchemy 2.0 (app builder), moving the prompt-to-UI designer to `design.appalchemy.ai` (pricing not published on its landing page).
- As of 2026-12-07, Google Stitch is an active Google Labs experiment, free with a Google account on daily credit quotas (docs: https://stitch.withgoogle.com/docs). Sources disagree on whether React or Flutter export is direct or only via agent handoff; check the docs. Google's other free AI dev tools from the same video: Antigravity (code editor and agent), AI Studio (quick Gemini apps), Opal (no-code AI workflows), Jules (GitHub coding agent). As of 2026-11-27, consumer Gemini Code Assist and Gemini CLI were retired in favour of Antigravity, and Project IDX/Firebase Studio closes on 22 March 2027.
- Claims that Stripe, Linear, and Airbnb use the exact `1.618` golden-ratio scale or that the human brain is "wired" for it are unverified/contested.

## Credits

- Claude Design prompt-to-prototype: video by @thevarunmayya (https://www.instagram.com/reel/DXR4fl2CIyN/); docs: [Anthropic Claude Design](https://www.anthropic.com/news/claude-design-anthropic-labs).
- Five design skills (Taste, Impeccable, Playwright CLI, Awesome Design): video by @chase.h.ai (https://www.instagram.com/reel/Dblx-7rJUPG/).
- Replit Design with Mobbin inspiration: video by @synsation_ (https://www.instagram.com/reel/Db6M964OrEb/); docs: [Replit Design docs](https://docs.replit.com/design/add-templates-and-inspiration).
- Website design stack (short version): video by @nateherkai (https://www.instagram.com/reel/DdJ5ynbDxqS/).
- Three design skills + Figma MCP + Playwright: video by @petergriffin.ai (https://www.instagram.com/reel/DerxrOmTkCt/).
- Unslop UI refactor trend: video by @griffinwooldridge1 (https://www.instagram.com/reel/DfGCFq_KBl7/); repo: [heydamir/unslop](https://github.com/heydamir/unslop).
- Top five frontend design skills (with Unslop & Design Extract): video by @chase.h.ai (https://www.instagram.com/reel/DfVVhQ6gGC-/); repo: [Manavarya09/design-extract](https://github.com/Manavarya09/design-extract).
- Golden-ratio spacing, layout, and type scale: video by @designmotionhq (https://www.instagram.com/reel/Df-drL4jt7Z/).
- Website inspiration sites directory: video by @hugomxnning (https://www.instagram.com/reel/Df--4CtAgrf/).
- AppAlchemy mobile UI generator: video by @setupsai (https://www.instagram.com/reel/DJY4D5-Rhmf/); site: [design.appalchemy.ai](https://design.appalchemy.ai).
- Six UI visual styles (glassmorphism to liquid glass): video by @ux.alok (https://www.instagram.com/reel/DT7pQUkjxbo/); docs: [Apple Liquid Glass](https://www.apple.com/newsroom/2025/06/apple-introduces-a-delightful-and-elegant-new-software-design/).
- Google Stitch and Google's free AI dev tools: video by @nick_saraev (https://www.instagram.com/reel/DSm-QQ_Dxh3/); docs: [Stitch](https://stitch.withgoogle.com), [Google's guide to choosing its AI developer tools](https://cloud.google.com/blog/products/ai-machine-learning/choose-the-right-google-ai-developer-tool-for-your-workflow).
- Grayscale-first, 60-30-10, one brand colour: video by @zerotoui (https://www.instagram.com/reel/DUs2eBcgr-k/).
- Primary skill repos: [pbakaus/impeccable](https://github.com/pbakaus/impeccable), [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill), [emilkowalski/skills](https://github.com/emilkowalski/skills), [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli), [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp).
