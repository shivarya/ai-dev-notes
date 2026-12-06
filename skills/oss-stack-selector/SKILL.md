---
name: oss-stack-selector
description: Selects one tool per job for a new app or startup, choosing between a low-cost managed free-tier stack (Vercel, Supabase, Clerk, PostHog, Sentry, Resend, Stripe) and self-hosted open-source tools (Coolify, PocketBase, Better Auth, Umami, GlitchTip, Penpot, Documenso), plus open-source replacements for paid apps (Notion, Asana, Calendly, Intercom, Loom, ElevenLabs, Wispr Flow, Semrush). Use when the user asks which hosting, database, auth or analytics services a new app should use, "how cheap can I run my SaaS", "is there an open-source alternative to X", wants to cut SaaS subscriptions, or is budgeting early hosting costs. For frontend framework or rendering choices, see frontend-architecture; for local LLMs, see run-local-llm; for free public data APIs, see public-api-finder.
---

# Open-Source & Low-Cost App Stack Selector

Pick one concrete tool per infrastructure or product need—either a ~$21/month managed free-tier startup stack to ship with minimal ops, or self-hosted open-source equivalents to eliminate recurring SaaS seat fees and keep data on your own server.

## When to use / when not to

**Use when:**
- Scoping a new web app, side project, or indie SaaS and choosing services for deploy, DB, auth, email, analytics, errors, and payments.
- Replacing monthly SaaS subscriptions (notes, project tracking, scheduling, support chat, screen recording, voice, dictation, SEO) with open-source GitHub projects.
- Deciding which stack pieces to wire in first (e.g., adding self-hosted analytics or Sentry-compatible error tracking).

**Do not use when:**
- Designing multi-region enterprise infrastructure or compliance-heavy regulated deployments.
- Choosing or serving local LLMs (see `run-local-llm`) or building PDF RAG pipelines (see `rag-document-pipeline`).

## Decision rules: Managed free-tier vs. self-hosted OSS

1. **Default to the managed free-tier stack** when validating an MVP solo or handling sensitive user data you do not want to patch, back up, and secure yourself. Only add services you actually use on day one (skip vector DBs unless doing RAG/semantic search).
2. **Switch a layer to self-hosted OSS** when free-tier limits approach paid tiers, you want data residency or offline execution, or you already run a ~$5/month Linux VPS (for example with Coolify).
3. **Start small when self-hosting:** Add **Umami** (one `<script>` tag) or **GlitchTip** (reuse existing Sentry SDKs via DSN) first before moving auth or databases onto self-managed hosts.

## Core app-builder stack compared

| Need | Managed / free-tier pick (as of mid-2026) | Self-hosted / OSS pick | Key trade-off |
|---|---|---|---|
| **AI coding** | Claude ($20/mo Pro) | — | Fixed monthly dev tool cost |
| **Hosting / deploy** | Vercel (free tier) | **Coolify** on ~$5/mo VPS | You run the server: see Coolify's documented minimum specs |
| **Backend / DB** | Supabase (free tier) | **PocketBase** | PocketBase uses single-binary SQLite (write-scale limit) |
| **Authentication** | Clerk (free tier) | **Better Auth** | Better Auth lives inside your app codebase/DB |
| **Analytics** | PostHog (free tier) | **Umami** | Umami is lightweight web analytics; PostHog adds product funnels |
| **Error tracking** | Sentry (free tier) | **GlitchTip** | GlitchTip accepts Sentry SDKs; reported to miss newer debug-ID source maps |
| **Uptime monitoring** | UptimeRobot (free tier) | GlitchTip (built-in uptime) | UptimeRobot free tier allows commercial use (as of Nov 2026) |
| **Payments** | Stripe (2.9% shown in the video; a fixed per-transaction fee usually applies too, varies by country) | — | Transaction-based; no monthly fee |
| **Domain & DNS** | Namecheap (~$12/yr) + Cloudflare (free) | — | Roughly $1/mo amortized |
| **Version control** | GitHub (free tier) | — | Standard remote hosting |
| **Transactional email** | Resend (free tier) | — | Needed even by self-hosted apps (SMTP) |
| **Cache / Vector DB** | Upstash Redis / Pinecone (free tiers) | — | Omit until caching or RAG requires them |
| **UI design** | Figma | **Penpot** | Penpot self-hosts via Docker Compose |
| **Document signing** | DocuSign | **Documenso** | Documenso requires SMTP + a PKCS#12 (`.p12`) signing cert |

## Quickstart commands for key self-hosted app tools

Before installing, check the official repo or docs and get the user's OK.

- **Coolify** ([coollabsio/coolify](https://github.com/coollabsio/coolify)) — on a fresh Linux VPS; check requirements in the [install guide](https://coolify.io/docs/start-with-self-hosted) and review `scripts/install.sh` in the repo first:
  ```bash
  curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
  ```
- **PocketBase** ([pocketbase/pocketbase](https://github.com/pocketbase/pocketbase)) — download the prebuilt archive from GitHub Releases and start the single binary (Admin UI at `http://127.0.0.1:8090/_/`):
  ```bash
  ./pocketbase serve        # Linux / macOS (Windows: .\pocketbase.exe serve)
  ```
- **Better Auth** ([better-auth/better-auth](https://github.com/better-auth/better-auth)) — install in your TypeScript project, then set `BETTER_AUTH_SECRET` (at least 32 high-entropy chars, e.g. `openssl rand -base64 32`) and `BETTER_AUTH_URL` in `.env` per the [installation docs](https://www.better-auth.com/docs/installation):
  ```bash
  npm install better-auth
  ```
- **Umami** ([umami-software/umami](https://github.com/umami-software/umami)) — run the repo's `docker compose up -d` (image `docker.umami.is/umami-software/umami:latest` with Postgres, as of 2026-12-06), add a website in the dashboard, then paste the tracking tag it gives you into `<head>`, which looks like:
  ```html
  <script defer src="https://analytics.yourdomain.com/script.js" data-website-id="your-website-uuid"></script>
  ```
- **GlitchTip** ([install docs](https://glitchtip.com/documentation/install); code on GitLab) — run the documented Docker Compose file (web UI on port 8000 by default), create a project, and paste the DSN GlitchTip shows into your existing Sentry SDK config.
- **Penpot** ([penpot/penpot](https://github.com/penpot/penpot)) — self-host on `http://localhost:9001`:
  ```bash
  curl -o docker-compose.yaml https://raw.githubusercontent.com/penpot/penpot/main/docker/images/docker-compose.yaml
  docker compose -p penpot -f docker-compose.yaml up -d
  ```
- **Documenso** ([documenso/documenso](https://github.com/documenso/documenso)) — pull `https://raw.githubusercontent.com/documenso/documenso/release/docker/production/compose.yml`, populate `.env` (Postgres, `NEXTAUTH_SECRET`, encryption keys, SMTP), mount a `.p12` certificate, and run `docker compose up -d`.

## Options compared: Nine SaaS tools & open-source replacements

Before installing, check the official repo or docs and get the user's OK.

| Paid SaaS | OSS alternative | How to run / install | Caveat & official repo |
|---|---|---|---|
| **Higgsfield** (images/video) | **Open-Generative-AI** | `git clone` + release bundle / config | Renamed from `Open-Higgsfield-AI`; still needs paid API keys (e.g. MuAPI). [Anil-matcha/Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI) |
| **ElevenLabs** (voice) | **Chatterbox** | `pip install chatterbox-tts` (developed on Python 3.11) | Needs a GPU for practical speed; blind-test preference (>6/10) is creator-reported. [resemble-ai/chatterbox](https://github.com/resemble-ai/chatterbox) |
| **Semrush** (SEO) | **OpenSEO** | `git clone` + `docker compose up -d` | Still requires a paid `DATAFORSEO_API_KEY`. [every-app/open-seo](https://github.com/every-app/open-seo) |
| **Notion** | **AppFlowy** | Desktop client; self-host via the official self-hosting guide | Self-hosting is a separate setup from the desktop app. [AppFlowy-IO/AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) |
| **Wispr Flow** (dictation) | **Handy** | Release download; also `winget install cjpais.Handy` / `brew install --cask handy` (community-maintained packages) | Runs offline locally via Whisper or Parakeet V3. [cjpais/Handy](https://github.com/cjpais/Handy) |
| **Asana** | **Plane** | Docker Compose, Kubernetes or all-in-one Docker per the [self-hosting docs](https://developers.plane.so/self-hosting/overview) | Review any setup script before running. [makeplane/plane](https://github.com/makeplane/plane) |
| **Calendly** | **Cal.diy** | `git clone` + `.env` + `docker compose up -d` | README recommends personal, non-production self-hosting only. [calcom/cal.diy](https://github.com/calcom/cal.diy) |
| **Intercom** | **Chatwoot** | Docker images per Chatwoot's self-hosting docs | Configure database, domain and SMTP in `.env`. [chatwoot/chatwoot](https://github.com/chatwoot/chatwoot) |
| **Loom** | **Cap** | Native macOS/Windows/Linux apps, or self-host Cap Web with `docker compose up -d` (`http://localhost:3000`) | Self-hosting needs S3-compatible storage (S3, R2, B2, MinIO and others). [CapSoftware/Cap](https://github.com/CapSoftware/Cap) |

## Caveats

- **Managed "free" tiers (as of mid–Nov 2026):** Free tiers have usage caps (monthly active users, database rows, events, bandwidth) that jump to paid plans as traffic grows. Stripe also charges a fixed per-transaction fee in addition to 2.9%. Prices and tier limits change—verify vendor pricing before committing.
- **Self-hosting operational burden:** Self-hosting shifts backups, OS updates, reverse-proxy TLS, SMTP setup, and security patching onto you. Think twice before self-hosting customer PII without dedicated ops.
- **Remote install scripts:** Coolify and Plane document `curl ... | bash` / `setup.sh` installers; inspect scripts before running them with root or Docker privileges.
- **GlitchTip vs. Sentry (per a Better Stack comparison, Dec 2026; not checked against GlitchTip docs):** newer Sentry SDK performance data needs extra configuration, and Sentry's newer debug-ID source-map upload flow is not supported.

## Credits

- Nine open-source alternatives to paid apps: video by @louis_rlee (https://www.instagram.com/reel/Df5EOoEsgzf/); repos: https://github.com/Anil-matcha/Open-Generative-AI, https://github.com/resemble-ai/chatterbox, https://github.com/every-app/open-seo, https://github.com/AppFlowy-IO/AppFlowy, https://github.com/cjpais/Handy, https://github.com/makeplane/plane, https://github.com/calcom/cal.diy, https://github.com/chatwoot/chatwoot, https://github.com/CapSoftware/Cap
- Startup tech stack (~$21/mo): video by @aikhanjum (https://www.instagram.com/reel/DZViwCHPFas/)
- Seven open-source tools for app builders: video by @techie007.dev (https://www.instagram.com/reel/DgeyHnfhJS4/); docs/repos: https://github.com/coollabsio/coolify, https://pocketbase.io/docs, https://www.better-auth.com, https://github.com/umami-software/umami, https://glitchtip.com/documentation/install, https://github.com/penpot/penpot, https://github.com/documenso/documenso
- One-tool-per-job app stack: video by @brandontlew (https://www.instagram.com/reel/DVv4rJ-gAst/)
