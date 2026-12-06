---
name: interactive-html-output
description: Picks the clearest output format for a human reader (loose ASD-STE100 prose, a diagram, a single-file HTML page, or an interactive playground from Anthropic's playground plugin) and builds verify-first three.js walkthroughs from floor plans. Use when the user says a markdown answer is too long to review, "show me the options side by side", "make it an HTML page", wants an interactive calculator, explorer or playground, asks for a plain-English (STE) explanation, or wants a floor plan turned into a 3D walkthrough. For static architecture or slide diagrams, see visual-diagrams.
---

# Interactive HTML Output

When AI context windows are large, human attention and review quality—not markdown token count—become the bottleneck. Match the output format to whether the reader needs fast agent scratch notes, scannable HTML artifacts for judgment, tactile playgrounds, or spatial 3D models.

## When to use

- Reviewing implementation plans, architecture trade-offs, diffs, or status reports where markdown walls get skimmed.
- Explaining complex math, finance, or system behavior with interactive sliders, tabs, or calculators.
- Exploring UI states, design tokens, SQL/regex parameters, or critique workflows through a live control panel.
- Converting a 2D floor plan into an interactive single-file `three.js` 3D walkthrough.

## When not to use

- Internal agent scratchpads, handoff notes, or specs you do not need to review line by line (keep those in markdown).
- Tech-stack architecture diagrams with vendor logos or Gemini/Napkin infographics — see `visual-diagrams`.
- Production frontend codebases or design-system extraction — see `ai-ui-design-polish`.

## Decision rule: the Three-Bucket + Clarity Ladder

Choose the cheapest format that still lets a human judge the work accurately:

| Format | Use when | Trade-off |
|---|---|---|
| **Markdown** (or ~80% ASD-STE100 prose) | Agent scratch notes, internal specs, quick written explanations | Fastest and cheapest in tokens; long markdown gets skimmed |
| **Diagrams** | Explaining flows, state transitions, or system structure | Clears up structure, but static |
| **Single-file HTML** | Plans, side-by-side approaches, annotated diffs, calculators, 3D models | Higher token cost; forces clear layout and interactive verification |
| **Playground HTML** | Tuning parameters, critiquing designs, clicking/dragging to generate feedback prompts | Adds controls + live preview + copy-to-prompt loop |
| **Custom explainer video** | Deep concept teaching (e.g., 3Blue1Brown-style scripted animation + TTS) | Highest effort/cost; needs external TTS such as ElevenLabs |

## 1. Clearer text when staying in prose (`~80% ASD-STE100`)

When a written explanation feels vague or padded, ask the model for a relaxed version of Aerospace Simplified Technical English (`ASD-STE100`)—short sentences, active voice, one idea per sentence—without enforcing the strict dictionary word list:

```text
Explain [topic] about 80% of the way to ASD-STE100: short sentences, active voice, one clear fact or instruction per sentence, keeping normal technical terms.
```

## 2. Single-file HTML for plans, reviews, and calculators

Ask the agent for a standalone, self-contained HTML file whenever you must make a decision or inspect numbers:

- **Compare options before planning:**
  ```text
  Present 3 architectural approaches side by side in a single self-contained HTML file with trade-offs, data flows, and collapsible details. Wait for my pick before writing the implementation plan.
  ```
- **Annotate code reviews or explainers:** Request collapsible sections, tabs, inline SVG figures, or an export button that copies structured feedback back into chat or markdown.
- **Interactive numeric explainers:** Turn formulas into live widgets:
  ```text
  Create an SIP calculator showing compounding year by year as a single self-contained HTML file with sliders and charts.
  ```

## 3. Tactile feedback with Anthropic's `playground` plugin

Use Anthropic's official `playground` plugin (`anthropics/claude-plugins-official`) when you need to *feel* options (sliders, toggles, visual critiques, or code/concept maps). Each playground is one HTML file with controls, a live preview, and a generated prompt with a copy button that you paste back into Claude.

Before installing, check the official repo or docs and get the user's OK.

```bash
# The official marketplace is usually registered already; if not:
/plugin marketplace add anthropics/claude-plugins-official

# Install the playground plugin
/plugin install playground@claude-plugins-official
```

Ask for a playground and describe what to explore; the skill ships templates for design playgrounds, data explorers, concept maps, document critiques, diff reviews and code maps:

```text
Build a playground to review the proposed auth refactor diff, with approve/reject notes per hunk and a prompt I can copy back.
```

## 4. Spatial 3D HTML walkthroughs (Verify-Before-Build pattern)

When generating a `three.js` 3D scene from a 2D image (such as an apartment floor plan), **never let the model jump straight to 3D code**. Chain the build in one conversation:

1. **Read and verify first:** Upload the floor plan and instruct the model to list every room's dimensions (sq ft and m), doors, windows, total area, and a top-down ASCII/text map—stopping for your OK before writing HTML.
2. **Build the 3D shell:** Generate one HTML file using `three.js` from a CDN, drawing rooms, 9-ft walls, and door/window cutouts purely in code (no external image assets).
3. **Iterate in the same thread:** Layer furniture with clearance rules (3 ft walkways), lighting/shadows, Walk + Tour camera controls, and style-switcher buttons in follow-up prompts.

For a six-step prompt chain, see [references/threejs-floorplan-prompts.md](references/threejs-floorplan-prompts.md).

## Options compared

| Approach | What it is for | When to pick it | Official link |
|---|---|---|---|
| Loose ASD-STE100 | Stripping fluff from prose answers | Quick concept explanations and docs | [ASD-STE100](https://www.asd-ste100.org/) |
| Custom single-file HTML | Side-by-side plans, annotated diffs, calculators, 3D scenes | Reviewing decisions or exploring numbers | [HTML Effectiveness](https://thariqs.github.io/html-effectiveness/) |
| `playground` plugin | Three-panel HTML explorers (controls + preview + copy prompt) | Iterative UI, query, code-map, or critique loops | [claude-plugins-official](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/playground) |
| Custom explainer video | Scripted visual + narrated lessons | Teaching complex topics with 3Blue1Brown-style pacing | Not published (prompt pattern only) |

## Caveats

- **Token cost vs review quality (as of 2026-12-06):** Generating HTML uses significantly more output tokens than markdown; reserve it for decisions, reviews, and tools you will actually open and inspect.
- **Strict ASD-STE100 trade-off:** Enforcing 100% ASD-STE100 compliance can strip technical terminology and sound robotic; the ASD-STE100 specification also warns that LLM output can look compliant while breaking strict grammar rules. Use the looser ~80% phrasing for developer explanations.
- **Karpathy 4-rung ladder provenance (as of 2026-12-06):** Secondary write-ups consistently trace the ladder (loose STE100 -> diagrams -> HTML -> explainer video) to an October 2026 X post by Andrej Karpathy, though the original X post URL was not verified directly.
- **3D walkthrough realism:** Procedural `three.js` furniture built from basic geometric shapes looks diagrammatic rather than photorealistic; treat marketing renders in social posts accordingly. Regional sales brochures that list only total/carpet area instead of room dimensions should be checked in meters before Step 2.
- **Video explainers:** The source suggests asking for a "3Blue1Brown style" explainer with an ElevenLabs API key for the voice; this needs a paid TTS key and rendering tools beyond plain HTML, and was not tested.

## Credits

- Three-bucket HTML review framework: video by `@designwithdonkeys` (https://www.instagram.com/reel/DYcclWBx-oC/); demos & essay by Thariq Shihipar: https://thariqs.github.io/html-effectiveness/; plugin: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/playground
- Four-rung clarity ladder (ASD-STE100, diagrams, HTML, video): video by `@forcceee_` (https://www.instagram.com/reel/DgDAH0MoJtj/); secondary write-ups: https://searchenginejournal.com/karpathy-llm-aircraft-manual-writing/591813 and https://explainx.ai/blog/karpathy-understand-llm-outputs-ste100-diagrams-html-video-2026
- Floor plan to 3D `three.js` walkthrough prompt chain: post by `@godofprompt` (https://www.instagram.com/p/DgLjYhsnGMT/)
