---
name: frontend-architecture
description: Independent-expert guidance for frontend architecture decisions - performance budgets and test devices, rendering strategy (static, SSR, streaming, hydration, CSR), server vs client state, micro-frontends vs modular monolith, design-system tokens, platform features before packages, and how to measure (CrUX vs RUM, INP). Use when choosing or reviewing a frontend stack or rendering approach, setting a performance budget, reviewing an architecture or PR for performance, deciding on micro-frontends, structuring state, choosing between a native browser feature and a UI library, or writing an ADR or blog take on frontend architecture. Not for vendor how-to (use the framework's own docs for APIs and settings).
---

# Frontend architecture: what independent experts say (as of 2026-12-06)

Built by researching the role "frontend architect" from independent practitioners and turning
the findings into a skill, plus saved notes on platform-first UI building.

**Source rule:** strategy and judgement come from independent practitioners (Alex Russell,
Harry Roberts, Cam Jackson / martinfowler.com, Dominik Dorfmeister "TkDodo"). Facts about APIs,
limits and settings come from official docs. web.dev is Google's, used here only for the
rendering taxonomy. Vendor blogs (Vercel, Nx, design-tool companies) are not used for advice.

**How to use this skill**
- Ground recommendations in the numbers and criteria below, and cite the source when the user
  will publish or present the reasoning.
- Say when something below is dated (the micro-frontends article is from 2019) or flagged as
  uncertain by its own author.
- When the user's own analytics (RUM, CrUX for their origin) exist, they beat every general
  number here. Both Russell and Roberts say so.
- If a question goes beyond this file, research it with the same source rule and say what you
  found is new.

## 1. Performance budgets and test devices

**Alex Russell, "The Performance Inequality Gap, 2026"** (infrequently.org, 24 Nov 2025)
https://infrequently.org/2025/11/performance-inequality-gap-2026/

- Reference network (global P75): **9 Mbps down / 3 Mbps up / 100 ms RTT**. Global firms
  should test slower (he suggests 5/1/100).
- Reference devices: Samsung Galaxy A24 4G class phone (A16 4G, A07 4G, Redmi Note 13 Pro 4G)
  and a sub-$250 Celeron laptop (HP 14, N4500).
- Critical-path budgets, two connections:

  | Target | JS share | Total | JS | Everything else |
  |---|---|---|---|---|
  | 3 s | JS-light (15%) | 2.0 MiB | 0.3 MiB | 1.7 MiB |
  | 3 s | JS-heavy (50%) | 1.2 MiB | 0.62 MiB | 0.62 MiB |
  | 5 s | JS-light | 3.7 MiB | 0.57 MiB | 3.2 MiB |
  | 5 s | JS-heavy | 2.3 MiB | 1.15 MiB | 1.15 MiB |

  Four connections instead of two shrink these (3 s budget to about 1.5 MiB). Consolidate
  origins and use HTTP/2 or HTTP/3. He gives no separate HTML or CSS budget.
- Where the web is: median mobile page 2.6 MiB; median mobile JS 680 KiB (P75 1.3 MiB); under
  half of origins pass Core Web Vitals on mobile.
- He uses P75 for consistency but argues P90-P95 users (emerging markets, older Android) are
  the ones to design for.
- DevTools network throttling is inaccurate; use link-level throttling on a real device.
- Pick architecture from your own RUM and session data, not framework popularity.

**Harry Roberts, "Low- and Mid-Tier Mobile for the Real World (2026)"** (csswizardry.com, 21 Jul 2026)
https://csswizardry.com/2026/07/low-and-mid-tier-mobile-for-the-real-world-2026/

- Test phones: low tier **Samsung Galaxy A17 5G**, mid tier **Galaxy A56 5G**; add a
  **Galaxy A07 4G** for emerging-market audiences (relevant for Indian traffic).
- Choosing devices: market share, hardware true to the tier, update longevity, realistic
  price, and reproducibility (same model name can differ by market).
- DevTools CPU throttling is "an approximation, not an answer": his physical-device results
  differed from it on three projects. WebPageTest presets: A17 roughly Pixel 5 preset, A56
  roughly Pixel 6/7; check the preset's CPU throttle, several use 1x.

## 2. Measuring: CrUX tells you there is a problem, RUM tells you where

**Harry Roberts, "Web-Perf Wednesday 008 - Good INP Rates Keep Falling"** (9 Sep 2026)
https://csswizardry.com/2026/09/web-perf-wednesday-008-good-inp-rates-keep-falling/

- Aug 2026 CrUX: good INP 85.3% of origins and falling every month since March (87.2%);
  good LCP 68.1%; CLS 81.5%; all three passing 55.6%. Chrome calls the INP decline
  concerning with no definitive cause yet.
- Explain your own INP before blaming the trend. Segment by route, interaction, device class,
  browser version, app release, tag-manager change and consent state.
- Check sample counts before trusting a small segment. Compare distributions, not only p75.
- Use the `web-vitals` attribution build and Long Animation Frames to split input delay,
  processing time and presentation delay.

## 3. Rendering strategy

**web.dev, "Rendering on the Web"** (Addy Osmani, Jason Miller; updated 5 Jan 2026)
https://web.dev/articles/rendering-on-the-web

- Default stance: prefer **server-side or static rendering over full rehydration**. It is
  "fine to mostly ship HTML with minimal JavaScript". Measure your bottleneck first.
- Static: fastest TTFB/FCP and good INP if JS is limited; every URL must be pre-generated.
- SSR: fast FCP, less JS; costs server time (TTFB).
- CSR: JS grows with the app and hurts INP; needs aggressive code-splitting and lazy loading.
- SSR + full rehydration: better FCP but can hurt TBT/INP, and serialized data duplicates the
  HTML. The page calls it rarely the best option on real-site data.
- Streaming SSR: earlier FCP by sending HTML in chunks. Progressive hydration: boot parts over
  time. Partial hydration (near-zero JS for inert parts) has proven hard to implement.
- Islands are not covered there. Treat islands as partial hydration done at the framework
  level (Astro, Fresh): good for content sites with pockets of interactivity; boundaries need
  design. This line is general knowledge, not from the sources above.

**Decision prompts to ask the user**
1. Is the page mostly content, mostly app, or mixed? Content leans static/SSR with little JS;
   a logged-in app can justify more client JS, but still within the budget table.
2. Which device and network cohort is P75 for this product (their RUM), and what does the
   budget table allow for it?
3. How much JS ships on the critical path today (gzip/brotli, measured), and which route is
   worst?
4. Does a server component or streaming change move JS off the client, or only move where it
   runs? Measure both before and after.

## 4. State: derive, do not sync

**TkDodo, "Deriving Client State from Server State"** (1 Sep 2025)
https://tkdodo.eu/blog/deriving-client-state-from-server-state

- Server state (fetched data, owned by the server, cached by e.g. TanStack Query) and client
  state (UI choices) are different things. Do not copy server data into client state.
- Do not use `useEffect` + `setState` to keep them in sync. Store the user's raw choice and
  derive the valid value at read time, e.g.
  `const selectedId = users?.some(u => u.id === selectedUserId) ? selectedUserId : null`,
  and defaults as `selection ?? users?.[0]`.
- Always read through the derived hook; treat the store as a record of what the user picked.
- Related: Kent C. Dodds, "Don't sync state, derive it".

## 5. Micro-frontends vs one app

**Cam Jackson, "Micro Frontends"** (martinfowler.com, 19 Jun 2019 - older, still the reference)
https://martinfowler.com/articles/micro-frontends.html

- What they buy you: smaller codebases, autonomous teams, incremental (strangler) upgrades,
  independent deployment. These are team-scaling benefits, not performance ones.
- Costs: duplicated dependencies (bigger bundles), slower later navigations, environment
  mismatch, operational and governance overhead.
- Fit: several autonomous teams with clear domain boundaries, gradual legacy migration, strong
  automation. Not a fit: a small app or one team, weak automation, payload-critical sites.
- If you do it: integrate at run time, not build time (build-time integration forces lockstep
  releases). Communicate as little as possible (custom events, callbacks, no shared state or
  domain models). Share UI components only, never domain logic; let a shared library emerge
  instead of building a "foundation platform" first. Auth belongs to the container. Test each
  piece alone plus a thin assembly test and consumer-driven contracts.
- The usual alternative is a modular monolith: one app, feature folders or internal packages,
  clear owners and boundaries.

## 6. Design systems and tokens (lighter evidence)

The independent sources found were thin; most material is from tool vendors. What is
consistent across them:
- Tokens in layers: primitives, then semantic tokens (and component tokens only when needed;
  two layers are enough for many teams).
- The W3C Design Tokens Community Group format is the interchange standard; prefer it over a
  tool-specific format.
- Treat the system as a product with owners, a contribution process and documented reasons
  for decisions (Nathan Curtis's framing).
Verify specifics before quoting them.

## 7. Platform first, components second

Every package added to the critical path spends the budget in section 1. Before adding one:

1. **Ask whether the browser does it already.** Modals: `<dialog>`. Tooltips, menus, popovers:
   the `popover` attribute. Page and state transitions: View Transitions. Coding agents often
   reach for a library here because they learned from older code.
2. **Give the agent current platform guidance.** Chrome's Modern Web Guidance is an agent skill
   plus CLI with guidance on 200+ web use cases and a scan for outdated patterns.
   Before installing, check the official repo or docs and get the user's OK.
   ```
   npx modern-web-guidance@latest install          # recommended route, needs Node.js 22+, auto-updates
   npx modern-web-guidance@latest legacy-scan .    # list outdated patterns in a project
   ```
   Claude Code plugin route (as of 2026-11-29):
   `claude plugin marketplace add GoogleChrome/modern-web-guidance` then
   `claude plugin install modern-web-guidance@googlechrome`.
3. **Text layout without reflow.** For magazine-style layout (text around images, columns,
   shapes) or measuring many text blocks, `@chenglou/pretext` measures once with canvas and
   lays out with arithmetic, avoiding DOM reads such as `getBoundingClientRect` that force
   reflow: `prepare(text, font)` once, then `layout(prepared, width, lineHeight)` on resize.
4. **Copy components as source, and check the licence.** When a visual effect really needs
   code, prefer registries that give you the source to own over runtime dependencies:
   - React Bits (reactbits.dev): animated text, backgrounds and components; install via
     shadcn/jsrepo, e.g. `npx shadcn@latest add @react-bits/SplitText-TS-TW`. Licence is
     MIT + Commons Clause (check before commercial use).
   - 21st.dev: community components, each with a prompt to paste into Cursor, Claude Code or
     Lovable. Free accounts can copy a limited number per day (as of 2025-11).
   Animated components are often heavy; measure them against the budget before shipping.
5. **Small CSS details compound.** Example: a pill button with `border-radius: 999px` looks
   off because the icon is not concentric and the curve eats the text padding. Use the real
   radius (`--pill: calc(var(--py) + 0.5lh)`), pull the icon in with a negative margin
   (`calc(var(--py) - var(--px))`), and add `r × (1 − π/4)` to the text end (Ariakit's
   technique). Put fixes like this in the design system once, not per component.

## Checklist for an architecture or PR review

- [ ] Critical-path bytes measured (compressed) and compared to the budget table for the
      target cohort.
- [ ] Tested on a real low-tier Android (A17/A07 class) or on link-level throttling, not only
      DevTools.
- [ ] Rendering choice justified: why not static/SSR with little JS? Rehydration cost known.
- [ ] INP checked per route and interaction with attribution, not only the CrUX p75.
- [ ] No server data copied into client state; derived values instead of sync effects.
- [ ] Micro-frontends only if there are several teams needing independent deploys.
- [ ] Third-party tags and consent banners measured (they move INP).
- [ ] Decision written down (ADR) with the numbers that drove it.
- [ ] No package added for something the platform does (`<dialog>`, `popover`, View Transitions).

## Keeping this current

Re-run the research every few months with the same source rule (independent practitioners
for judgement, official docs for facts), update the dated numbers above, and show the user
the diff before saving. Next places to look: Russell's yearly "Performance Inequality Gap"
post, csswizardry.com's Web-Perf Wednesday series, and the monthly CrUX release notes.

## Credits

- Sections 1-6: the expert sources linked in each section (Alex Russell, Harry Roberts,
  Cam Jackson on martinfowler.com, TkDodo, web.dev).
- Modern Web Guidance: video by @thebotfather.ai (https://www.instagram.com/reel/DfuzpzwBsa4/);
  docs: https://github.com/GoogleChrome/modern-web-guidance,
  https://developer.chrome.com/docs/modern-web-guidance/get-started
- Pretext: video by @thevarunmayya (https://www.instagram.com/reel/DWjhZLnAWce/);
  repo: https://github.com/chenglou/pretext
- Pill-button CSS: video by @ariakitjs (https://www.instagram.com/reel/DgQdaYhCFeA/)
- React Bits: video by @setupsai (https://www.instagram.com/reel/DKcSlITTjtU/);
  repo: https://github.com/DavidHDev/react-bits
- 21st.dev: video by @itsjamesmwild (https://www.instagram.com/reel/DRZX7mPkcjB/);
  docs: https://help.21st.dev/community/components
