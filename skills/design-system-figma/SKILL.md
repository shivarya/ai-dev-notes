---
name: design-system-figma
description: Grounds AI-built frontends in an explicit design spec, either a DESIGN.md file (VoltAgent/awesome-design-md, getdesign.md, aura.build) or a Figma file read through Figma's official MCP server and its figma-design-to-code skill. Use when the user wants a site to "look like Stripe/Linear/Notion", asks for a DESIGN.md, wants every page, app, deck or promo to stay on brand, says "connect Figma to Claude Code", or pastes a Figma frame link to turn into code instead of a screenshot. For polishing a generic AI-built UI, design skills, colour and spacing rules, or extracting tokens from a live site, see ai-ui-design-polish; for frontend architecture and design-token strategy decisions, see frontend-architecture.
---

# Design Systems via DESIGN.md and Figma MCP

Asking a coding agent to build UI from vague adjectives or flat Figma screenshots leads to guessed spacing, inconsistent typography, and off-brand components. Ground the session in either a version-controlled `DESIGN.md` specification or live Figma layer/variable context via Figma's official MCP server.

## When to use / when not to

**Use when:**
- Starting a web or app frontend and wanting an agent to follow a concrete brand or reference design system (`DESIGN.md`).
- Keeping multiple deliverables (web app, landing page, deck) visually consistent with one brand spec.
- Implementing an existing Figma design in Claude Code using live layout, token, and component data.

**Do not use when:**
- Polishing an existing AI-built UI without a Figma file or `DESIGN.md`, choosing visual styles/colour ratios, or extracting tokens from a live website's DOM via Playwright (`design-extract`) — see `ai-ui-design-polish`.

## Decision rules

| Starting point | Approach | Primary artifact / tool |
|---|---|---|
| Want a known product's visual language as a clean base | Drop a `DESIGN.md` into the project root | `VoltAgent/awesome-design-md` or `getdesign.md` |
| Have brand guidelines and want repeatable multi-surface output | Combine `DESIGN.md` + HTML reference + front-end skills | 3-layer `DESIGN.md` remix (`aura.build` or local spec) |
| Have a Figma frame/component link | Connect Figma MCP and invoke `figma-design-to-code` | `figma@claude-plugins-official` |

## Step 1: Adopt a `DESIGN.md` from `awesome-design-md` or `getdesign.md`

A `DESIGN.md` (format from Google Stitch) captures visual theme, colour tokens, typography, component specs, layout rules, depth/shadows, do's and don'ts, responsive behaviour, and agent prompt guidance in plain markdown.

Before installing, check the official repo or docs and get the user's OK.

1. Browse [getdesign.md](https://getdesign.md) or [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (MIT; also includes `preview.html` and `preview-dark.html` per brand).
2. Add the chosen `DESIGN.md` to your project root, either by copying `design-md/<brand>/DESIGN.md` from the repo or with the getdesign.md CLI (npm package `getdesign`; `list` shows the available slugs):
   ```bash
   npx getdesign@latest add <slug>
   ```
3. Instruct the coding agent to read and enforce it:
   ```text
   Read DESIGN.md in the project root before writing any UI. Use its colour tokens, typography hierarchy, spacing, and component rules for this page/component.
   ```
4. Reuse structural visual tokens and layout patterns only—do not copy third-party logos, brand names, or trademarks.

## Step 2: Keep outputs on-brand with the 3-layer `DESIGN.md` workflow

When a single `DESIGN.md` still drifts across different outputs (apps, decks, promos), pair three inputs together on every design task:

1. **Layer 1 — Remixed `DESIGN.md`:** Start from a community `DESIGN.md` (for example via [aura.build](https://www.aura.build) or `awesome-design-md`), then update its colours, typography, and brand voice against your own brand guidelines (e.g., a `branding.pdf`) and save it as `DESIGN.md`.
2. **Layer 2 — Reference HTML:** Keep one concrete `reference.html` demonstrating a finished screen in that system so the agent sees target proportions, spacing, and shadows in code.
3. **Layer 3 — Execution skills:** Pair the spec with front-end skills, for example from [aura.build/skills](https://www.aura.build/skills) or the design skills in `ai-ui-design-polish`.
4. Attach `DESIGN.md`, `reference.html`, and the active skills together whenever prompting for a new page or surface.

*(Note: Exact click-by-click download/remix steps inside Aura's JS-rendered web UI and pricing are not published in static docs; if you are using your own repo without Aura, maintain `DESIGN.md` and `reference.html` directly in git.)*

## Step 3: Implement Figma designs with Figma MCP (`figma-design-to-code`)

Instead of pasting screenshots, connect Figma's official MCP server so Claude reads real auto-layout properties, typography, design variables, SVG assets, and Code Connect mappings to your existing codebase components.

Before installing, check the official repo or docs and get the user's OK.

1. **Install the official plugin (recommended):** This bundles both the MCP configuration and Figma's skills:
   ```bash
   claude plugin install figma@claude-plugins-official
   ```
   Restart Claude Code, run `/plugin`, select `figma` under **Installed**, press Enter to sign in, and approve OAuth access in the browser.
2. **Or configure the remote MCP manually** (if plugin installation is restricted):
   ```bash
   claude mcp add --scope user --transport http figma https://mcp.figma.com/mcp
   ```
   Start a new session, run `/mcp`, choose `figma`, and select **Authenticate**. This route connects the MCP server only; it does not install Figma's skills.
3. **Verify the active skill name (plugin route):** Run `/skills` and confirm **`figma-design-to-code`** is available. (Note: the older `implement-design` / `figma-implement-design` skill was removed in May 2026.)
4. **Prompt with a node-level Figma URL** (must include both the file key and `node-id`):
   ```text
   Convert this Figma design into production code matching our existing design system and components (use figma-design-to-code): <https://www.figma.com/design/...?...&node-id=...>
   ```

## Options compared

| Tool / approach | What it is for | When to pick it | Official source |
|---|---|---|---|
| `awesome-design-md` / `getdesign.md` | Ready-made `DESIGN.md` files for dozens of well-known sites | Fast styling baseline when no Figma file exists | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) |
| 3-layer `DESIGN.md` remix (`aura.build`) | Custom brand `DESIGN.md` + reference HTML + UI skills | Multi-surface brand consistency across apps, pages, and decks | [aura.build/skills](https://www.aura.build/skills) |
| Figma MCP (`figma-design-to-code`) | Live design-context extraction and Code Connect mapping | Implementing specific Figma frames 1:1 into code | [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide) |

## Caveats

- As of 2026-12-06, `figma-implement-design` / `implement-design` is obsolete (removed from `figma/mcp-server-guide` in May 2026); use `figma-design-to-code` instead.
- Remote Figma MCP (`https://mcp.figma.com/mcp`) requires OAuth authentication and a Figma URL containing both file key and node ID; write-to-canvas capabilities on the remote server remain beta as of 2026-12-06.
- Video claims of specific `aura.build` catalogue counts (621 design systems, 104 skills) and exact UI download/remix steps or pricing could not be verified from static fetches as of 2026-12-06.
- Do not copy trademarks or logos from public `DESIGN.md` inspirations; `awesome-design-md` extracts publicly visible CSS tokens only.

## Credits

- `getdesign.md` and `awesome-design-md`: video by @techie007.dev (https://www.instagram.com/reel/DXKgYQ9k7xa/); primary sources: [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md), [getdesign.md](https://getdesign.md/about).
- 3-layer `DESIGN.md` remix workflow: video by @gregisenberg (https://www.instagram.com/reel/DZiSjs1RVaq/); primary sources: [aura.build/skills](https://www.aura.build/skills), [Cognite Aura DESIGN.md concept](https://docs.cognite.com/aura-design-system/what-is-aura).
- Figma MCP and `figma-design-to-code`: video by @shai.hq (https://www.instagram.com/reel/DWL5C0LARe1/); primary sources: [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide), [Figma MCP remote server docs](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation).
