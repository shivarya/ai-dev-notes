---
title: Three things to set up after buying a domain (app subdomain, email subdomains, sitemap)
summary: Put the app on an app. subdomain, send app and marketing email from two separate subdomains with SPF, DKIM and DMARC via Resend, and submit a sitemap.xml to Google Search Console.
tags: [domains, dns, cname, email, resend, spf, dkim, dmarc, seo, sitemap, launch]
source_url: https://www.instagram.com/reel/DezDKtehnGW/
author: "@buildwithnico"
posted: 2026-10-22
use_when: just bought a domain for an app or SaaS; launching a website; setting up transactional or marketing email; email landing in spam; getting a site indexed by Google
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
Nico Burkart's pre-launch checklist after buying a domain: split the app from the marketing site with a subdomain, split app emails and marketing emails onto their own subdomains, and get the public pages indexed with a sitemap.

## Key points
1. **App on a subdomain:** add a **CNAME** record named `app` pointing to where the app is hosted. The main domain stays the marketing homepage, so the marketing/design team can change it without touching the app codebase.
2. **Two email subdomains:** one for app emails (sign-ups, billing), one for marketing emails, separate from the main domain in case emails ever get flagged as spam. In **Resend**, add the subdomains and configure **SPF, DKIM and DMARC**.
3. **Sitemap:** once the homepage is on the main domain, create a `sitemap.xml` listing all public pages, then in **Google Search Console** ask Google to index them.

## Details
Comments: one viewer called it rare genuine DNS advice; another doubted the isolation, saying a subdomain flagged for spam affects the whole domain (see research below).

## Filled in from research
- **Resend's own guidance:** send transactional mail from a separate, warmed-up subdomain (e.g. `auth.example.com` or `notify.`) and marketing from another; a reputation problem on the marketing subdomain is then less likely to hurt transactional mail, and you can turn open/click tracking off for transactional mail only. Sources: [Resend: subdomain or root domain?](https://resend.com/docs/knowledge-base/is-it-better-to-send-emails-from-a-subdomain-or-the-root-domain), [Resend deliverability tips](https://resend.com/blog/top-10-email-deliverability-tips), [Resend domains docs](https://resend.com/docs/dashboard/domains/introduction).
- **On the commenter's doubt:** sources say "less likely", not "immune"; the organisational domain still carries some shared reputation.
- **DMARC is on you:** verifying a domain in Resend adds SPF and DKIM records, but you add the DMARC record yourself ([Resend add a domain](https://resend.com/docs/add-a-domain)).
- **Gotcha:** a third-party guide says Resend suppression lists are team-wide, so an address suppressed after a marketing bounce may also miss a password reset ([Unspam](https://unspam.email/deliverability/resend)); unverified.
- Related saved notes: [startup tech stack for about $21/month](../tips/2026-06-08-startup-tech-stack-about-21-dollars-a-month.md).
