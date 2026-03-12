# SEO FAQ

---

## Q1: When should I use static `metadata` vs `generateMetadata()`?

Use static `metadata` when the values are known ahead of time. Use `generateMetadata()` when metadata depends on route params, Prisma data, CMS content, or other runtime inputs.

**Use static `metadata` for**
- root layouts
- pricing, about, legal, and landing pages
- route groups with stable copy

**Use `generateMetadata()` for**
- blog posts, docs, changelog entries
- public profile pages
- any page that builds canonicals or OG data from database values

```typescript
import type { Metadata } from "next";

export async function generateMetadata({
  params,
}: {
  params: Promise<{ slug: string }>;
}): Promise<Metadata> {
  const { slug } = await params;
  const post = await getPost(slug);

  return {
    title: post?.title ?? "Post Not Found",
    description: post?.excerpt,
  };
}
```

**Next.js 16 note:** streamed metadata is supported, but official docs distinguish between JS-capable crawlers and HTML-limited bots. Next.js handles HTML-limited bots with its `htmlLimitedBots` logic, and file-based metadata still overrides `generateMetadata()`.

---

## Q2: How are OG images cached, and how do I force a refresh?

There are two different caches to think about:

1. **Your Next.js/app/CDN cache**
2. **Social platform preview caches**

For Next.js metadata images, `opengraph-image.tsx` and `twitter-image.tsx` are statically optimized by default unless you use dynamic APIs or uncached data.

```typescript
export const revalidate = 3600;
```

Use `revalidate` or explicit dynamic behavior only when the image truly changes often.

**For platform preview refreshes**
- Prefer changing the actual image URL when the visual changes materially
- Use platform refresh tools where they exist
- Treat the historical Twitter Card Validator as optional and potentially login-gated
- LinkedIn Post Inspector refreshes previews for future shares, not already-published posts

**Good default:** keep `1200x630` as the default preview size and version the `og:image` URL when necessary.

---

## Q3: How often should I update my sitemap, and do `changeFrequency` / `priority` matter?

`changeFrequency` and `priority` are hints, not ranking controls. The most important sitemap fields are:

- canonical URL correctness
- real `lastModified` timestamps
- public-only URL coverage

```typescript
{
  url: `${APP_URL}/blog/${post.slug}`,
  lastModified: post.updatedAt,
  changeFrequency: "monthly",
  priority: 0.7,
}
```

For large sites, use `generateSitemaps()` instead of forcing one huge file.

**Caching note:** `sitemap.ts` is cached by default unless you use a Dynamic API or dynamic config.

---

## Q4: How do I keep auth pages and dashboard pages out of search results?

This is the most common SEO mistake in SaaS apps.

**Correct rule:** do not use `robots.txt Disallow` on the same pages where you rely on `noindex`.

Why:
- crawlers must fetch the page to see the `noindex` directive
- `robots.txt` is for crawl control, not deindexing
- `noindex` inside `robots.txt` is not supported

**Recommended approach**

1. **For crawlable utility pages** such as sign-in, sign-up, reset password:
   - add `robots: { index: false, follow: false }`
   - keep them out of the sitemap
   - do not block them in `robots.txt`

2. **For truly private dashboard routes**:
   - require auth first
   - redirect or return unauthorized when appropriate
   - omit from the sitemap
   - optionally use `noindex` on layouts that still render HTML shells

3. **For crawl-budget control only**:
   - use `robots.ts` for things like internal API endpoints or non-public machine paths

```typescript
export const metadata: Metadata = {
  robots: {
    index: false,
    follow: false,
  },
};
```

```typescript
export default function robots(): MetadataRoute.Robots {
  return {
    rules: [{ userAgent: "*", allow: "/", disallow: ["/api/private/"] }],
  };
}
```

---

## Q5: Does SSR vs static generation materially affect SEO?

For most public pages, both static rendering and server rendering are SEO-friendly. What matters is that meaningful HTML is available in the initial document and the page is fast.

What actually matters more than SSR vs static:
- TTFB and Core Web Vitals
- correct metadata and canonicals
- internal linking and sitemap coverage
- keeping important content out of client-only `useEffect()` fetches

**Good defaults for this boilerplate**
- landing page / pricing / docs index -> static when possible
- blog and docs detail pages -> static or cached dynamic
- dashboard and billing -> authenticated and not intended for search

---

## Q6: How should I structure SEO for a SaaS with a blog?

Use layout-level shared metadata for the blog section, then set article-specific metadata per post.

```text
src/app/
  (marketing)/
    page.tsx
    pricing/page.tsx
    blog/
      layout.tsx
      page.tsx
      [slug]/
        page.tsx
        opengraph-image.tsx
        twitter-image.tsx
```

**Important correction:** do not set `openGraph.type = "article"` at the whole blog layout level, because that incorrectly marks the blog index as an article. Put article-specific OG metadata on the individual post pages.

For large content libraries, move the blog into its own sitemap using `generateSitemaps()`.

---

## Q7: Is heavy client-side code bad for SEO in Next.js?

Not automatically, but critical content should still come from server-rendered output whenever possible.

Google can execute JavaScript, but many preview bots and some crawlers are more limited. Use Client Components for interactivity, not for the main content that explains what the page is about.

**Safe**
- Server Components for main copy
- Client Components for filters, tabs, and interactions
- Prisma or cached fetches in server code

**Risky**
- fetching the primary page content inside `useEffect()`
- hiding meaningful copy until a click or scroll event
- infinite scroll with no crawlable pagination

---

## Q8: What changed in 2025-2026 that is worth adding to my SEO workflow?

Four updates are especially relevant for modern SaaS teams:

- **INP replaced FID** as a Core Web Vital in March 2024 — Interaction to Next Paint is now the standard responsiveness metric; target under 200ms. Sites that passed under FID may fail INP because it measures all interactions, not just the first one.
- **Search Console branded vs non-branded filtering** helps separate brand demand from actual discovery growth
- **Bing Webmaster Tools AI Performance** adds visibility into Copilot / AI answer citations
- **IndexNow** remains a practical way to accelerate discovery for Bing and participating engines

These do not replace the basics, but they are useful once the metadata, sitemap, and Core Web Vitals foundation is already in place.
