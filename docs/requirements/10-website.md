# 10 Website: valxperts.com (`WEB`)

## Where the site is today

The repo holds a Next.js 14 App Router site with eight routes (home, services, industries, approach, why us, about, careers, contact), plain CSS in `app/globals.css`, Zoho placeholders for CRM, Desk, Projects and Recruit, and Vercel deployment. It markets ValXperts **validation services** only.

Gaps against the brand package and the platform plan:

- Colours are off-brand: the site uses emerald `#10B981`, cobalt `#2563EB` and navy `#0A1420`, not Deep Ink, Signal Blue, Verify Teal, Pass Green and Paper.
- `components/Logo.tsx` re-types the wordmark in Ubuntu instead of using the supplied files, which the logo rules forbid; the favicon is a typed "X" in emerald.
- No product pages, pricing, demo request, trust center or login to the platform.

## Website direction

Keep one domain and one brand, with two offers side by side: **the ValXpert platform** (software) and **ValXperts services** (consulting that implements and validates it, plus independent CSV/CQV work). Services stay because they sell the platform, de-risk adoption and fund the build. The home page leads with the platform and keeps services one click away.

Subdomains: `app.` (product login), `docs.` (user and admin docs), `trust.` (trust center), `status.` (status page).

### Target sitemap

```
/                         Home: platform-first hero, proof, services band
/platform                 Overview: lifecycle diagram, screenshots
/platform/validation      Authoring, execution, deviations, trace matrix
/platform/configuration   No-code record types, workflows, environments
/platform/compliance      Part 11 / Annex 11 controls mapped to features
/platform/ai              AI assist and its guardrails
/platform/deployment      SaaS, dedicated, customer cloud (comparison table)
/solutions/{csv-csa, equipment-qualification, process-validation, cleaning-validation, analytical-method-validation}
/compare/{kneat, valgenesis, paper-and-spreadsheets}  Factual comparisons
/pricing
/services                 Existing page, kept
/industries               Existing page, kept and extended
/resources                Blog, guides, Part 11 checklist, webinars
/trust                    Redirect to trust.valxperts.com
/about, /careers, /contact (existing)
/demo                     Book a demo
/legal/{privacy, terms, dpa, cookies}
```

## Requirements

### WEB-001 Move into the monorepo
Priority: Must · Phase: 0

Covered by `ARC-001`.

### WEB-002 Rebrand to the logo package
Priority: Must · Phase: 0

Acceptance criteria
- [ ] Replace the colour variables in `globals.css` with the tokens in file 09 (map emerald → Signal Blue for primary CTAs using `--vx-signal-600`, cobalt → Signal Blue, navy → Deep Ink, off-white → Paper). Pass Green appears only where it means "passed", "compliant" or "approved", and in the logo's full stop.
- [ ] Hero aurora and illustration gradients use Signal Blue → Verify Teal.
- [ ] `Logo.tsx` renders the supplied SVG wordmark (on-light in the nav, on-dark in dark bands and footer).
- [ ] Favicons, apple-touch icon, web manifest and Open Graph images come from the logo package; `themeColor` is Deep Ink.
- [ ] Visual regression screenshots of all routes before and after are attached to the PR.

### WEB-003 Platform pages
Priority: Must · Phase: 3

Acceptance criteria
- [ ] Pages in the sitemap under `/platform` and `/solutions`, each with a clear problem → how ValXpert solves it → proof → CTA structure.
- [ ] Product screenshots and short loops are captured from the real app (seeded demo tenant), not mock-ups, from Phase 3 onward. Before that, pages use labelled illustrations and a "join the early access list" CTA.
- [ ] `/platform/compliance` has a table mapping each Part 11 and Annex 11 clause to the platform feature and requirement ID.

### WEB-004 Header, CTAs and login
Priority: Must · Phase: 0

Acceptance criteria
- [ ] Nav: Platform (mega menu), Solutions, Services, Pricing, Resources, Company; right side: Log in (to `app.valxperts.com`) and a primary "Book a demo" button.
- [ ] Services pages keep "Book an assessment" as their CTA.
- [ ] Existing Zoho portal links move under a "Customer portals" item in the footer and Company menu.

### WEB-005 Demo and lead capture
Priority: Must · Phase: 0

Acceptance criteria
- [ ] `/demo` form (name, work email, company, role, validation types of interest, region, message) posts to Zoho CRM (decision, 2026-12-02) via the Zoho CRM API or webform through a server action with spam protection (honeypot + Turnstile) and rate limiting.
- [ ] Consent checkbox and privacy link; no marketing email without opt-in (GDPR).
- [ ] Thank-you page offers a calendar booking link.

### WEB-006 Pricing page
Priority: Should · Phase: 3

Acceptance criteria
Decision (Akhil, 2026-12-02): pricing is dynamic. The page shows a price calculated from the buyer's choices rather than fixed list prices.

- [ ] An interactive estimator: edition (e.g. Starter, Professional, Enterprise), number of named users by role type (authors/approvers vs executors vs read-only), number of sites, add-on modules (validation types, AI assist, offline execution, integrations), deployment option (SaaS, dedicated, customer cloud) and billing term (annual, multi-year).
- [ ] Currency follows the visitor's region (USD, EUR, INR) with a manual switch.
- [ ] Prices, tiers, discounts and module rules live in a versioned price book (JSON in the repo or the CMS from `WEB-013`) that marketing can change without a code deploy; the page shows the price book's effective date.
- [ ] "Get a quote" sends the configured estimate to Zoho CRM as a lead/deal with all selections (`WEB-005`); Enterprise and customer-cloud selections show "Contact sales" instead of a number.
- [ ] The estimate is clearly labelled as an estimate; the binding price is the signed quote.

### WEB-007 Compare pages
Priority: Should · Phase: 4

Acceptance criteria
- [ ] Factual, sourced comparisons with a "last reviewed" date; no claims about competitors that cannot be backed by their public material; legal review before publishing.

### WEB-008 Resources and SEO
Priority: Should · Phase: 3

Acceptance criteria
- [ ] MDX-based blog and guides with authors, dates and categories; RSS.
- [ ] Gated downloadable assets (Part 11 checklist, CSA guide, URS template) feed the CRM.
- [ ] Per-page metadata, Open Graph images, JSON-LD (Organization, SoftwareApplication, Article, FAQ), sitemap.xml, robots.txt, canonical URLs.

### WEB-009 Performance, accessibility, privacy
Priority: Must · Phase: 0

Acceptance criteria
- [ ] Lighthouse (mobile) ≥ 95 performance, 100 accessibility, 100 best practices, 100 SEO on home, platform and demo pages.
- [ ] WCAG 2.2 AA; reduced-motion variants for HeroWords, Reveal and StatsRow animations.
- [ ] Cookie consent with analytics off until consent (privacy-friendly analytics such as Plausible preferred).
- [ ] Security headers (CSP, HSTS, frame-ancestors, referrer policy).

### WEB-010 Product naming
Priority: Must · Phase: 3

Decision (Akhil, 2026-12-02): the platform is named **ValXpert**; the company and brand stay **ValXperts**.

Acceptance criteria
- [ ] "ValXpert" is used consistently for the product across site, app and docs, and "ValXperts" for the company, services and domain.
- [ ] A trademark clearance check for "ValXpert" in the launch regions is completed before `/platform` pages go live.

### WEB-011 Free trial sign-up
Priority: Could · Phase: 4

Acceptance criteria
- [ ] Self-serve trial creates a Sandbox-only tenant (`OPS-001`) with sample data and a guided tour; sales is notified.

### WEB-012 Trust center
Priority: Must · Phase: 4

Acceptance criteria
- [ ] `trust.valxperts.com` lists security practices, certifications (with status, not overstated), sub-processors, data residency regions, AI data use, uptime, and a request form for the vendor validation pack and SOC 2 report under NDA.

### WEB-013 Content management
Priority: Could · Phase: 4

Acceptance criteria
- [ ] Marketing can edit page copy and publish blog posts without a developer, via a git-based CMS or headless CMS; preview before publish. The same CMS holds the pricing price book (`WEB-006`).
