---
name: visual-diagrams
description: "Produces static visuals from text: tech-stack architecture diagrams with real vendor logos (stack-diagram skill), infographics from Gemini Deep Research reports (Gemini Canvas), and editable diagrams from pasted notes or prose (Napkin AI). Use when the user asks to \"draw our stack\", wants an architecture diagram for a README or design doc, says \"turn this report into an infographic\", or wants a flowchart or slide graphic from notes. For interactive HTML reviews or playgrounds, see interactive-html-output; for raster-to-SVG tracing, see image-svg-editing."
---

# Visual Diagrams

Turn plain-English tech stack descriptions, long research reports, or rough notes into clean architecture diagrams and editable infographics without drawing boxes by hand. Pick the tool that matches your source material and target format, then follow its exact workflow.

## When to use

- Creating a tech-stack architecture diagram with official vendor logos for a README, design doc, or slide deck.
- Turning a dense research report into a shareable visual infographic.
- Converting bullet points, frameworks, or prose paragraphs into quick, editable diagrams for presentations.

## When not to use

- Interactive HTML code reviews, sliders, calculators, or 3D walkthroughs — see `interactive-html-output`.
- Tracing an existing PNG, JPG, or WebP logo into an SVG — see `image-svg-editing`.
- Production application UI design or component styling — see `ai-ui-design-polish`.

## Choosing a tool

| If your input is... | Use | Output format |
|---|---|---|
| A tech stack or service list (for a repo/README) | `stack-diagram` skill | Self-contained HTML (light/dark), PNG, React TSX |
| A Gemini Deep Research or brainstorm report | Gemini Canvas (`Create` -> `Infographic`) | Interactive web infographic |
| Pasted notes, outlines, or prose for slides | Napkin AI (`napkin.ai`) | Editable canvas; PNG, PDF, PPT, SVG |

## 1. Tech-stack architecture diagrams with `stack-diagram`

`stack-diagram` is an open-source agent skill (`caru-ini/stack-diagram`) for Claude Code, Codex, Cursor and other skills-compatible agents. It draws your stack with the vendors' own logos and renders every diagram in light and dark themes.

Before installing, check the official repo or docs and get the user's OK.

### Requirements
- Python 3.9+ for the build scripts.
- Network access at build time (logos are downloaded, not bundled).
- Playwright with Chromium if exporting PNG files.

### Install

```bash
npx skills add caru-ini/stack-diagram
```

For Claude desktop or web apps, download `stack-diagram.zip` from the repository's GitHub Releases page and upload it as a custom skill. You can also inspect or clone `https://github.com/caru-ini/stack-diagram`.

### Generate a diagram

Describe the stack in one or two plain-English sentences, naming the services and how they connect:

```text
Draw our app: Next.js on Vercel calls a Hono API, Postgres on Neon, Clerk for auth, Stripe for payments, GitHub Actions deploys.
```

The default output is one self-contained HTML file with fonts and logos inlined, so it renders offline. PNGs, a dependency-free React component, or a Claude artifact can be produced from the same file.

- After drawing, the skill offers to post the diagram to a public gallery (`stacks.caru.moe`). It posts only after you say yes twice; decline unless the stack is meant to be public.

## 2. Research reports to infographics with Gemini Canvas

Use Gemini Canvas when your starting point is a long Gemini Deep Research report or structured brainstorm.

1. Open [gemini.google.com](https://gemini.google.com), turn on **Canvas** (or **Deep Research**) from the tools menu, and run your research or brainstorming prompt.
2. Wait for the finished report to open in Canvas.
3. Click **Create** at the top right of the Canvas and select **Infographic** (other options include web page, quiz and audio overview).
4. Refine layout, color theme, or highlighted takeaways with follow-up prompts in chat, then share the generated output.

## 3. Prose and notes to editable visuals with Napkin AI

Use Napkin AI when you already have written paragraphs, lists, or frameworks and want editable diagrams quickly.

1. Go to [napkin.ai](https://www.napkin.ai) and paste your text or outline.
2. Click the **lightning (generate)** icon beside the text block to generate candidate diagrams.
3. Pick a visual, then edit text, colours and layout on the canvas.
4. Export PNG or PDF on the free plan; SVG and PPT export, and removing Napkin branding, need a paid plan.

## Options compared

| Tool | What it is for | When to pick it | Official link |
|---|---|---|---|
| `stack-diagram` | Agent skill for software architecture diagrams | Documenting codebases, READMEs, and cloud stacks with real vendor logos | [caru-ini/stack-diagram](https://github.com/caru-ini/stack-diagram) |
| Gemini Canvas | Turning Gemini research reports into infographics | Summarizing Deep Research outputs inside Gemini | [Gemini Canvas](https://gemini.google/overview/canvas/) |
| Napkin AI | Converting pasted text into editable business/concept visuals | Building quick slide graphics, process charts, and post visuals from notes | [napkin.ai](https://www.napkin.ai) |

## Caveats

- **`stack-diagram` attribution & licensing (as of 2026-12-06):** The source reel withheld the repo link; `caru-ini/stack-diagram` was matched by name, workflow, and output format. Code and docs are MIT-licensed and fonts are SIL OFL 1.1; fetched vendor logos remain subject to their respective trademarks.
- **Gemini Canvas availability (as of 2026-12-06):** Exact menu labels (`Create` -> `Infographic`) can vary by platform, region, date and account tier. Google's [Deep Research help page](https://support.google.com/gemini/answer/15719111) confirms the Create menu; the claim that the infographic exposes an interactive HTML Code/Preview toggle comes from a third-party guide and was not directly confirmed in Google's docs.
- **Napkin AI pricing and export limits (as of 2026-12-06):**
  - **Free ($0):** 500 AI credits a week (about 1 credit per word selected for generation), unlimited editing, PNG and PDF export, Napkin branding on visuals.
  - **Plus ($9 per person a month):** 10,000 credits a month, PPT and SVG export, no Napkin branding.
  - **Pro ($22 per person a month):** 30,000 credits a month, custom branding and font uploads.
  - The page says annual billing is 25% cheaper than monthly. Check [napkin.ai/pricing](https://www.napkin.ai/pricing) before quoting prices.

## Credits

- Stack Diagram Claude Code skill: video by `@maherjilani` (https://www.instagram.com/reel/DfaY_zBvE88/); repo: https://github.com/caru-ini/stack-diagram
- Gemini Canvas Infographic: video by `@digitalsamaritan` (https://www.instagram.com/reel/DKuSGyuRSnE/); docs: https://support.google.com/gemini/answer/15719111 and https://gemini.google/overview/canvas/
- Napkin AI text-to-visuals: video by `@setupsai` (https://www.instagram.com/reel/DMm6RtPTHXk/); docs: https://www.napkin.ai/pricing
