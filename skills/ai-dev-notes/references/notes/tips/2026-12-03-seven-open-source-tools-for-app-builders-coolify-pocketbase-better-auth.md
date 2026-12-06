---
title: Seven open-source tools to replace paid services when building apps (Coolify, PocketBase, Better Auth, Umami, GlitchTip, Penpot, Documenso)
summary: Free, self-hostable picks for hosting, realtime database, auth, analytics, error tracking, UI design and document signing, which Claude Code can wire into a project.
tags: [open-source, self-hosting, coolify, pocketbase, better-auth, umami, glitchtip, penpot, documenso, indie-dev, claude-code]
source_url: https://www.instagram.com/reel/DgeyHnfhJS4/
author: "@techie007.dev"
posted: 2026-12-03
language: hi
use_when: starting a side project or app and choosing hosting, database, auth, analytics or error tracking; trying to cut SaaS costs; looking for a self-hosted alternative to Vercel, Firebase, Auth0, Google Analytics, Sentry, Figma or DocuSign
accuracy: verified
reviewed: 2026-12-06
---

## TL;DR
A quick list (in Hindi and English): if you are building apps, use these seven open-source tools instead of paid ones. The creator's tip at the end: hand the reel to Claude Code and let it work out how to wire everything in.

## Key points
| Need | Tool | Replaces (Note: typical paid service, not named in the reel) |
|---|---|---|
| Hosting / deploys | **Coolify**, on a ~$5 server | Vercel, Heroku, Netlify |
| Realtime database | **PocketBase** | Firebase, Supabase |
| Authentication | **Better Auth** | Auth0, Clerk |
| Analytics | **Umami** | Google Analytics |
| Error tracking | **GlitchTip** (uses Sentry's SDKs) | Sentry |
| UI design | **Penpot** | Figma |
| Document signing | **Documenso** | DocuSign |

The transcript's machine translation mangles some names ("Glitchtrip", "PenPod", "Cumans"); the names above are the real projects.

## Details
**How to apply**
- Start with one: Umami (one script tag) or GlitchTip (point an existing Sentry SDK at its DSN) are the quickest wins.
- Self-hosting moves the work to you: backups, updates and security patches. Fine for side projects; think twice for anything holding customer data.

## Filled in from research
- **PocketBase:** an open-source backend in a single binary: embedded SQLite with realtime subscriptions over WebSockets, built-in auth, an admin dashboard and REST-style API, with JS and Dart SDKs. SQLite can limit scale for large apps. Source: [PocketBase docs](https://pocketbase.io/docs).
- **GlitchTip:** open-source, Sentry API-compatible error tracking and uptime monitoring; existing Sentry SDKs work by pointing them at the GlitchTip DSN. Gaps reported: newer Sentry SDK performance data needs extra config, and the newer debug-ID source-map upload flow is not supported. Source: [Better Stack comparison](https://betterstack.com/community/comparisons/sentry-vs-glitchtip/).
- **Documenso:** "the open source DocuSign alternative", self-hostable with Docker images. Source: [documenso/documenso](https://github.com/documenso/documenso/).
- Coolify, Better Auth, Umami and Penpot are well-known open-source projects in the roles listed; not re-checked here.

Related: the same creator's [five-tip Claude setup](../ai/2026-11-30-five-tip-claude-setup-model-split-html-explanations-verifiers-two-agents.md).
