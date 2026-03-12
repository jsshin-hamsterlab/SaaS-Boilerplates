# /saas-seo - SEO Optimization Skill

## Overview

This skill implements production-grade SEO for the Next.js App Router SaaS boilerplate. It focuses on the current Next.js 16 metadata stack: typed metadata, file-based metadata routes, structured data, social previews, and Core Web Vitals monitoring.

SEO in App Router is mostly about using the framework's built-in primitives correctly. Third-party tools matter later for monitoring, keyword research, AI visibility, and competitive analysis.

---

## Decision Flowchart

```text
What are you trying to improve?

├── Search ranking / discoverability
│   ├── Missing titles, descriptions, canonicals -> metadata
│   ├── Public pages not discovered -> sitemap
│   ├── Duplicate URLs -> canonical + route hygiene
│   └── Slow recrawl on Bing / partners -> IndexNow
│
├── Social sharing appearance
│   ├── Bad preview image -> opengraph-image / twitter-image
│   ├── Wrong title or description -> openGraph + twitter metadata
│   └── Preview cache not refreshing -> new image URL + platform refresh tools
│
├── Rich results / entity understanding
│   ├── SaaS product or pricing page -> SoftwareApplication + Offer schema
│   ├── Company trust signals -> Organization schema
│   └── Blog / changelog -> Article schema
│
├── Core Web Vitals / performance
│   ├── Need real user data -> Speed Insights or Web Analytics
│   ├── Need search-side field data -> Search Console
│   └── Need enterprise alerting -> Datadog RUM / New Relic
│
└── Private or utility pages showing in search
    ├── Sign-in / sign-up / reset pages -> `noindex`
    └── Auth-only dashboard URLs -> protect with auth and omit from sitemap
```

---

## SEO Priority Order for This Boilerplate

This is a SaaS app, so public marketing routes matter most. Authenticated routes should not be discoverable in search.

**Priority 1 - Must have**
- `metadataBase` in the root layout
- Title, description, and canonical on every public route
- `noindex` on crawlable utility routes such as sign-in, sign-up, reset password
- Dashboard pages protected by auth and omitted from the sitemap

**Priority 2 - Important**
- `opengraph-image.tsx` and `twitter-image.tsx`
- `sitemap.ts` for public URLs only
- `robots.ts` for crawl policy, not deindexing
- Search Console verification
- `<html lang>` and clean internal linking

**Priority 3 - Growth**
- Typed JSON-LD for Organization, SoftwareApplication, Offer, and Article
- Dynamic OG images for blog, docs, changelog
- Core Web Vitals monitoring with real user data
- Bing Webmaster Tools and optional IndexNow support

**Priority 4 - Advanced**
- `generateSitemaps()` for very large URL sets
- hreflang and locale-aware canonicals
- AI visibility tracking in Search Console / Bing Webmaster Tools
- Budget or enterprise SEO suites for content strategy

---

## What Next.js Handles Automatically

- Metadata merging from layouts down to pages
- File-based metadata routes such as `sitemap.ts`, `robots.ts`, `opengraph-image.tsx`, and `twitter-image.tsx`
- Generated metadata images via `next/og`
- Static optimization for metadata route handlers unless you use dynamic APIs or uncached data
- Since Next.js 15.2, streamed `generateMetadata()` for JS-capable crawlers
- Blocking metadata for HTML-limited bots via the default `htmlLimitedBots` handling

**Important:** File-based metadata has higher priority than `metadata` and `generateMetadata()`. If both exist, the file-based route wins.

---

## 2025-2026 Notes Worth Knowing

- Next.js 16 changed metadata route params to promises for dynamic image routes and `generateSitemaps()` IDs
- INP (Interaction to Next Paint) replaced FID (First Input Delay) as a Core Web Vital in March 2024 and is now the primary responsiveness metric; target INP under 200ms; FID is no longer measured
- Search Console added branded vs non-branded query filtering in late 2025
- Bing Webmaster Tools added AI Performance public preview in February 2026
- AI visibility is now bundled into some SEO suites, so keyword tooling increasingly overlaps with answer-engine monitoring
- Imgix transitioned all monthly subscribers to a credit-based model in August 2025; legacy tier names (Starter, Basic, Growth) are no longer offered to new customers

---

## Project State Scan

Before making changes, scan the current project state:

```bash
# 1. Existing metadata
rg -n "export const metadata|generateMetadata" src/app --type tsx --type ts

# 2. Existing metadata routes
rg --files src/app | rg "sitemap|robots|opengraph-image|twitter-image|manifest"

# 3. Existing structured data
rg -n "application/ld\\+json|schema-dts" src --type tsx --type ts

# 4. Existing public routes accidentally indexed
rg -n "robots:" src/app --type tsx --type ts

# 5. Current marketing data sources
rg -n "prisma\\.|@/lib/prisma|supabase" src --type tsx --type ts
```

---

## Files to Create or Modify

Typical additions:
- `src/app/opengraph-image.tsx`
- `src/app/twitter-image.tsx`
- `src/app/sitemap.ts`
- `src/app/robots.ts`
- `src/app/(dashboard)/layout.tsx` or equivalent private layout metadata

Typical modifications:
- `src/app/layout.tsx`
- public marketing pages such as `src/app/page.tsx` and `src/app/pricing/page.tsx`
- crawlable auth routes such as sign-in, sign-up, reset password

---

## Verification Checklist

```bash
# 1. Type safety
npm run type-check

# 2. Build for metadata/runtime issues
npm run build

# 3. Inspect generated metadata
curl -s http://localhost:3000 | rg "<title|canonical|og:|twitter:"

# 4. Validate sitemap and robots
curl -s http://localhost:3000/sitemap.xml | head -40
curl -s http://localhost:3000/robots.txt

# 5. Check private routes are not in the sitemap
curl -s http://localhost:3000/sitemap.xml | rg "dashboard|billing|sign-in|sign-up"

# 6. Validate structured data externally
# https://validator.schema.org/
# https://search.google.com/test/rich-results
```

See `faq.md` Q4 for the correct relationship between `noindex` and `robots.txt`.
