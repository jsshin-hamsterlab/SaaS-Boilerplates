# SEO Tools Comparison

In Next.js App Router, SEO is mostly about choosing the right built-in API first and adding external tooling only when the project has real growth or observability needs.

---

## Metadata: Next.js Built-in vs `next-seo`

### Next.js Metadata API (Recommended)

**Availability:** Built into modern App Router projects and current in Next.js 16.x.

```typescript
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "My SaaS",
  description: "Description here",
};
```

```typescript
import type { Metadata } from "next";

export async function generateMetadata({
  params,
}: {
  params: Promise<{ slug: string }>;
}): Promise<Metadata> {
  const { slug } = await params;
  return { title: `Post ${slug}` };
}
```

**Pros**
- Zero dependency and first-class TypeScript support
- Automatic metadata merging across nested layouts
- Since Next.js 15.2, `generateMetadata()` can stream for JS-capable crawlers
- HTML-limited bots are handled separately by Next.js via `htmlLimitedBots`
- Works with file-based metadata routes: `sitemap.ts`, `robots.ts`, `opengraph-image.tsx`, `twitter-image.tsx`

**Cons**
- App Router only
- More explicit than older component-style SEO helpers

**Important:** File-based metadata overrides `metadata` and `generateMetadata()`.

### `next-seo` (Legacy / Pages Router)

**Package:** `next-seo`  
**Use case:** Pages Router projects and legacy codebases

**Verdict:** Do not add `next-seo` to this boilerplate. Use the native Metadata API and migrate legacy Pages Router code with `migration.md`.

---

## Sitemap: built-in `sitemap.ts` vs `next-sitemap`

### Next.js built-in `sitemap.ts` (Recommended)

```typescript
import type { MetadataRoute } from "next";

export default function sitemap(): MetadataRoute.Sitemap {
  return [
    { url: "https://yourdomain.com", lastModified: new Date() },
    { url: "https://yourdomain.com/pricing", lastModified: new Date() },
  ];
}
```

**Pros**
- Zero config and zero extra package
- Typed output with `MetadataRoute.Sitemap`
- Cached by default unless you opt into dynamic behavior
- Supports `generateSitemaps()` for very large URL sets

**Cons**
- You own the URL enumeration
- Large sites need explicit batching logic

### `next-sitemap`

**Use case:** Mature codebases that already rely on a post-build sitemap step

```javascript
module.exports = {
  siteUrl: "https://yourdomain.com",
  generateRobotsTxt: true,
  exclude: ["/dashboard/*", "/billing/*"],
};
```

**Pros**
- Familiar post-build workflow
- Useful when migrating legacy static sites

**Cons**
- Extra dependency and post-build step
- Less aligned with App Router's native metadata conventions

**Verdict:** Use built-in `sitemap.ts` for new work. Reach for `next-sitemap` only when you are already committed to that workflow or have a migration reason.

---

## OG / Social Image Generation

### `next/og` with file-based metadata images (Recommended)

```typescript
import { ImageResponse } from "next/og";

export const alt = "My App";
export const size = { width: 1200, height: 630 };
export const contentType = "image/png";

export default function Image() {
  return new ImageResponse(<div>My App</div>, size);
}
```

**Pros**
- Built into Next.js
- `opengraph-image.tsx` and `twitter-image.tsx` are first-class metadata routes
- Literal image files and `.alt.txt` companions are also supported
- Generated images are statically optimized by default unless you use dynamic APIs or uncached data

**Cons**
- CSS support is narrower than normal React UI
- Complex brand-heavy image composition takes extra effort

### Cloudinary / Imgix

Useful if your team wants a hosted transformation pipeline or non-developer marketing control.

- **Cloudinary:** credit-based pricing. Free plan includes 25 monthly credits. Paid plans start at `$99/mo` monthly or `$89/mo` annual (Plus tier).
- **Imgix:** fully credit-based as of August 2025. All monthly subscribers were migrated off legacy tiers (Starter, Basic, Growth) to credit bundles. Free trial includes 30 days and 100 credits. Contact Imgix for current bundle pricing.

**Verdict:** For a SaaS boilerplate, stick with `next/og` first. Use Cloudinary or Imgix only when marketing or design operations need hosted image workflows.

---

## Structured Data

### Manual JSON-LD + `schema-dts` (Recommended)

```typescript
import type { SoftwareApplication, WithContext } from "schema-dts";

const schema: WithContext<SoftwareApplication> = {
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  name: "My SaaS",
  operatingSystem: "Web",
};
```

**Pros**
- Zero runtime dependency beyond optional type definitions
- Full control over schema shape
- Easier to keep aligned with product and pricing data

**Cons**
- You own validation and maintenance

### Small JSON-LD helper packages

There are lightweight packages in the ecosystem, but they do not provide enough value over direct JSON-LD injection to justify extra surface area in this boilerplate.

**Verdict:** Prefer hand-authored JSON-LD with `schema-dts` types.

---

## Robots / Crawl Policy

### Next.js built-in `robots.ts` (Recommended)

```typescript
import type { MetadataRoute } from "next";

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [{ userAgent: "*", allow: "/", disallow: ["/api/private/"] }],
    sitemap: "https://yourdomain.com/sitemap.xml",
  };
}
```

**Pros**
- Native App Router convention
- Typed output and cached by default
- Good for crawl policy and bot-specific directives

**Cons**
- Easy to misuse for deindexing

**Important:** Do not block a page in `robots.txt` if you rely on that page's `noindex` meta tag. Crawlers must be able to fetch the page to see `noindex`.

---

## Core Web Vitals Monitoring

### Google Search Console (Free, required)

Best source of search-side field data and indexing feedback.

### Vercel Speed Insights

Best lightweight RUM choice if you deploy on Vercel and want page-level Core Web Vitals.

### Vercel Web Analytics

Useful for traffic analytics and custom events. It complements Speed Insights rather than replacing it.

### Datadog RUM / New Relic

Enterprise-grade observability when SEO performance needs to be correlated with backend behavior and alerting.

**Verdict:** Search Console + Speed Insights is the right default. Add Web Analytics for marketing analytics, then move to Datadog or New Relic only when the team actually needs enterprise observability.

---

## SEO Suite / Competitor Landscape

### Ahrefs

Strong backlink index, rank tracking, and AI visibility features. Still a top choice for early-stage SaaS content strategy once free tooling stops being enough.

### Semrush

Broadest all-in-one SEO/content suite. Better when content operations, keyword clustering, and team workflows matter as much as backlinks.

### Moz

Still viable, but less central in modern SaaS SEO stacks than Ahrefs or Semrush.

### Mangools / Seobility

Budget-friendly alternatives worth considering for lean teams that want keyword and audit tooling without enterprise pricing.

---

## Summary Recommendation Table

| Concern | Recommended | Alternative |
|---|---|---|
| Page metadata | Next.js Metadata API | `next-seo` only for legacy Pages Router |
| Sitemap | built-in `sitemap.ts` | `next-sitemap` for legacy post-build workflows |
| Robots | built-in `robots.ts` | none needed |
| Social images | `next/og` via file-based routes | Cloudinary / Imgix for hosted transformations |
| Structured data | JSON-LD + `schema-dts` | small helper packages if team insists |
| CWV monitoring | Search Console + Speed Insights | Datadog RUM / New Relic |
| SEO suite | Free tools first, then Ahrefs or Semrush | Mangools / Seobility for budget-conscious teams |
