---
name: website-launch-security
description: Prepares a domain (app subdomain, separate transactional and marketing email subdomains with SPF, DKIM and DMARC via Resend, sitemap in Google Search Console), five pre-build security documents referenced from CLAUDE.md, and a 20-item pre-launch audit prompt for Claude Code. Use when the user just bought a domain, asks "what DNS records do I need", has email landing in spam, is about to vibe code or commission an app that will hold real user data, or asks "is my site ready to launch" or for a pre-launch checklist. For browser automation or mobile device QA, see browser-mobile-qa; for visual design polish, see ai-ui-design-polish.
---

# Website Launch, Domain DNS, and Pre-Release Security

Ship a new site or AI-built web app without leaking keys, breaking email deliverability, or skipping basic legal, SEO, and security checks. Follow three layers in order: domain and email DNS setup, pre-build security rules anchored in `CLAUDE.md`, and a 20-item pre-launch code and browser audit.

## When to use / when not to

**Use when:**
- Configuring DNS, transactional/marketing email subdomains, and indexing right after buying a domain.
- Starting an AI-coded or contractor-built app that will store user accounts or client data.
- Running a final pre-launch check across security, legal pages, SEO, accessibility, forms, and mobile layout.

**Do not use when:**
- Automating logged-in browser flows or running multi-device mobile QA—see `browser-mobile-qa`.
- Polishing visual design tokens or layout hierarchy—see `ai-ui-design-polish`.

## Steps

### 1. Split domain, email subdomains, and search indexing

1. **Separate app from marketing site:** Add a `CNAME` record for `app.<yourdomain>` pointing to your app host. Keep the root domain (`<yourdomain>`) for the marketing site so landing-page edits do not require touching app deployments.
2. **Isolate transactional and marketing email:** Send auth/billing mail from one subdomain (e.g., `notify.<yourdomain>` or `auth.<yourdomain>`) and marketing campaigns from another (e.g., `updates.<yourdomain>`). In Resend (**Domains → Add Domain**), add each subdomain, copy the DKIM and SPF records it generates (`TXT` plus `MX` or `CNAME`) into your DNS exactly as shown, and send from addresses on that exact subdomain. If your DNS host is Cloudflare, leave any `CNAME` unproxied or verification fails. Turn off open/click tracking on transactional mail.
3. **Add DMARC yourself:** Resend's records cover SPF and DKIM; after the domain verifies, add the `_dmarc.<subdomain>` `TXT` record at your DNS provider yourself. Start in monitor mode, then tighten once reports pass:
   ```text
   v=DMARC1; p=none; rua=mailto:dmarc-reports@yourdomain.com;
   ```
   Move `p=none` to `p=quarantine` or `p=reject` only after confirming legitimate mail passes.
4. **Publish `sitemap.xml` and index:** Place `sitemap.xml` (and `robots.txt`) on the marketing root domain, open **Google Search Console → Indexing → Sitemaps**, enter `sitemap.xml` (or `sitemap_index.xml`), click **Submit**, and confirm status reaches **Success**.

### 2. Write five security docs before vibe coding or commissioning

Before building features that handle real users, create five concise markdown files under `docs/security/` and reference them from `CLAUDE.md` so generated code follows them by default:

1. `docs/security/security-rules.md` — Input validation/sanitization rules and secrets management (no API keys or passwords in client bundles or git).
2. `docs/security/login-rules.md` — Who may sign in, session lifetimes, and role-based access control (RBAC) boundaries.
3. `docs/security/data-rules.md` — What user/client data is stored, how it is processed, and retention/deletion rules for your jurisdictions.
4. `docs/security/threat-map.md` — Concrete attack surfaces mapped before launch and scheduled for penetration testing.
5. `docs/security/launch-checklist.md` — Evidence/verification links proving every required control exists before launch.

Use [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) (v5.0.0 as of May 2025) for items 1–3 and the [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) for item 4. Before shipping, ask Claude Code to audit the codebase against all five files, list every gap, and resolve them one by one.

### 3. Run the 20-item pre-launch audit in Claude Code

Run this prompt from your project root (pair it with Playwright or Lighthouse to verify speed, contrast, and mobile layout rather than relying on static code inspection alone):

```text
Go through my site against this launch checklist:
1. Privacy policy page
2. Terms page
3. API keys off the front end
4. Force HTTPS
5. Cookie banner (if you need one)
6. Meta title and description on every page
7. Social preview image
8. Favicon
9. Sitemap and robots.txt
10. Alt text on every image
11. Compress images
12. Check load speed
13. Fix colour contrast
14. Test on mobile
15. Custom 404 page
16. Fix broken links
17. Form validation
18. Spam protection on forms
19. Analytics
20. One clear call to action per page

For each one, tell me pass or fail and show me where in the code. Then fix the fails one at a time and ask me before anything that changes how the site looks.
```

## Caveats

- **Subdomain isolation is not total immunity:** As documented by Resend (checked 2026-11-22), sending from separate subdomains reduces the chance that marketing reputation hurts transactional delivery, but the organisational root domain still shares some reputation.
- **Resend suppression list gotcha (unverified):** A third-party guide claims Resend suppression lists are team-wide, meaning a marketing bounce could suppress a transactional password reset if both share the same Resend team; verify against current Resend team/suppression settings before launch.
- **DM-gated builder questions not published:** `@michaelpkocher`'s specific contractor/builder question list is gated behind a DM flow and is not published; use OWASP ASVS v5.0.0 and the Threat Modeling Cheat Sheet instead.
- **Cookie banner applicability:** Item 5 in the 20-item checklist depends on user jurisdiction and what tracking scripts you load; verify legal requirements for your audience.

## Credits

- Domain, email subdomains, and sitemap setup: video by `@buildwithnico` (https://www.instagram.com/reel/DezDKtehnGW/); docs: [Resend subdomain guide](https://resend.com/docs/knowledge-base/is-it-better-to-send-emails-from-a-subdomain-or-the-root-domain), [Resend add a domain](https://resend.com/docs/add-a-domain), [Resend DMARC](https://resend.com/docs/dashboard/domains/dmarc), [Google Search Console sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)
- Five pre-build security documents: video by `@michaelpkocher` (https://www.instagram.com/reel/DgLVi-ktoRQ/); docs: [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/), [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)
- 20-item launch checklist and Claude Code prompt: video by `@caleb_henry01` (https://www.instagram.com/reel/DgNjBzrBaBo/)
