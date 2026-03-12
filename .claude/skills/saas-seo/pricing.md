# SEO Pricing

Most technical SEO in Next.js is free. Costs show up when you need search analytics, AI visibility tooling, competitive research, or enterprise observability.

All pricing below was refreshed against public vendor pages in March 2026.

---

## Built-in / Free Foundation

| Tool | Cost | Notes |
|---|---|---|
| Next.js Metadata API | Free | Built into Next.js |
| `next/og` image routes | Free | `opengraph-image.tsx` and `twitter-image.tsx` |
| built-in `sitemap.ts` | Free | Native App Router metadata route |
| built-in `robots.ts` | Free | Native App Router metadata route |
| `schema-dts` | Free | Type-only dependency for JSON-LD |
| Google Search Console | Free | Search performance and indexing feedback |
| Google PageSpeed Insights | Free | Lab performance data |
| Lighthouse | Free | Local auditing |
| Bing Webmaster Tools | Free | Secondary search + AI performance reporting |
| IndexNow | Free | Useful for Bing / partner recrawl acceleration |

---

## Core Monitoring and Performance

### Google Search Console

**Cost:** Free

Use this first. It gives you impressions, clicks, average position, indexing issues, and Core Web Vitals field data from Chrome users.

### Vercel Web Analytics

**Public pricing** (updated May 2025 — pricing reduced ~80% from previous rates)
- `Hobby`: 50,000 included events/month
- `Pro`: 100,000 included events/month, then `$0.00003 / event` (`$3 / 100,000`) for overages
- `Web Analytics Plus`: `$10/month` add-on (extended reporting window and more features)
- `Enterprise`: custom

**Good for**
- marketing traffic analytics
- UTM analysis
- custom event tracking tied to public pages

**Do not confuse this with Speed Insights.** Web Analytics is traffic/event analytics, not dedicated CWV telemetry.

### Vercel Speed Insights

**Public pricing**
- `Hobby`: free on 1 project, first 10,000 data points included
- `Pro`: `$10/project/month` plus `$0.65 / 10,000` extra data points
- `Enterprise`: custom

**Good for**
- page-level Core Web Vitals
- quick RUM setup on Vercel
- SEO performance triage without full observability tooling

### Datadog RUM

**Public pricing**
- Browser and Mobile RUM: `$1.50 / 1,000 sessions` billed annually
- Browser and Mobile RUM: `$1.80 / 1,000 sessions` monthly
- Browser and Mobile RUM: `$2.20 / 1,000 sessions` on-demand
- Session Replay add-on: `$2.50 / 1,000 sessions` billed annually

**Verdict:** strong for larger teams, overkill for most early-stage SaaS apps.

### New Relic Browser Monitoring

**Public pricing model**
- platform-included, usage-based
- `Free`: 100 GB ingest/month, 1 full platform user, unlimited basic users
- `Standard` / `Pro`: `$0.40/GB` beyond free
- `Data Plus`: `$0.60/GB`
- user-seat pricing also applies depending on edition

**Verdict:** viable if your team already uses New Relic. Otherwise, Speed Insights is usually the simpler path.

---

## Keyword, Audit, and AI Visibility Suites

### Ahrefs

**Public pricing** (monthly billing)
- `Starter`: `$29/month`
- `Lite`: `$129/month` (or `$108/month` billed annually)
- `Standard`: `$249/month` (or `$208/month` billed annually)
- `Advanced`: `$449/month` (or `$374/month` billed annually)
- `Enterprise`: `$1,499/month` (or `$1,249/month` billed annually)
- Ahrefs Webmaster Tools: free for verified sites

**Best for**
- backlinks
- rank tracking
- content gap work
- AI visibility features layered onto classic SEO workflows

**Recommendation:** start with free Webmaster Tools, then move to Lite or Standard once SEO becomes a real acquisition channel.

### Semrush

**SEO Classic plans** (monthly billing)
- `Pro`: `$139.95/month`
- `Guru`: `$249.95/month`
- `Business`: `$499.95/month`

**Semrush One** (announced October 2025) — bundles the SEO Toolkit with the AI Visibility Toolkit
- `Starter`: `$199/month`
- `Pro+`: `$299/month`
- `Advanced`: `$549/month`

Annual billing gives approximately 17% off. Semrush also sells individual add-ons (AI Visibility, Content Kit) that can be added to classic plans.

**Best for**
- content operations
- keyword clustering
- team workflows
- broader marketing-suite use

### Moz Pro

**Public pricing** (monthly billing)
- `Starter`: `$49/month` (or `$39/month` billed annually)
- `Standard`: `$99/month` (or `$79/month` billed annually)
- `Medium`: `$179/month` (or `$143/month` billed annually)
- `Premium`: `$239/month`

The previous "Large" tier ($299/month) no longer appears on the public pricing page as of 2026. Annual billing saves approximately 20%.

**Verdict:** solid but no longer the default recommendation for most SaaS teams.

### Budget-friendly alternatives

These are worth considering if you need keyword research but cannot justify Ahrefs or Semrush yet:

- **Mangools** - lower-cost keyword and SERP tooling
- **Seobility** - lower-cost audit and on-page tooling

---

## Hosted Social Image Services

These are optional. Use them only if you outgrow `next/og`.

### Cloudinary

**Public pricing**
- `Free`: `$0`
- `Plus`: `$99/month` monthly or `$89/month` annual
- `Advanced`: `$249/month` monthly or `$224/month` annual
- `Enterprise`: custom

Cloudinary is now credit-based. The free plan includes 25 monthly credits.

### Imgix

**Public pricing** (credit-based model — fully transitioned August 2025 for monthly subscribers, annual plans at next renewal)
- Free trial: 30 days, 100 credits, no credit card required
- Self-serve bundles: credit-based, contact Imgix for current bundle tiers and prices
- `Enterprise`: custom

The legacy named tiers (Starter $25, Basic $75, Growth $300) are no longer offered to new customers. All features including AI tools, video, and advanced transformations are now available across all plans; credits are consumed across storage, delivery, and transformations.

---

## Recommendation by Stage

| Stage | Tools | Monthly Cost |
|---|---|---|
| Pre-launch | Next.js built-ins + Search Console + Lighthouse | `$0` |
| Early launch | + Speed Insights or Web Analytics | `$0` to low usage-based |
| SEO becoming meaningful | + Ahrefs Webmaster Tools or Ahrefs Lite | `$0` to `$129` |
| Content-led growth | + Semrush Pro or Ahrefs Standard | `$139.95` to `$249` |
| Enterprise observability | + Datadog RUM or New Relic | usage-based |

---

## Bottom Line

You do not need paid tooling to make this boilerplate SEO-correct. Paid tools help you measure, prioritize, and expand, but they do not replace good metadata, correct canonicals, a clean sitemap, fast pages, and sensible indexing rules.
