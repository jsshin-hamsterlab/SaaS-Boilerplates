# SEO Migration Guide

Use this guide when migrating from legacy SEO patterns to the current Next.js App Router metadata stack.

---

## Migrating from `next-seo` to the Metadata API

`next-seo` still works for older Pages Router projects, but it adds no value in this boilerplate.

### 1. Audit current usage

```bash
rg -n "next-seo|NextSeo|DefaultSeo|JsonLd" src --type tsx --type ts
```

### 2. Replace `DefaultSeo` with root layout metadata

```typescript
// Before
import { DefaultSeo } from "next-seo";

export default function App({ Component, pageProps }) {
  return (
    <>
      <DefaultSeo
        title="MyApp"
        titleTemplate="%s | MyApp"
        description="Default description"
      />
      <Component {...pageProps} />
    </>
  );
}
```

```typescript
// After
import type { Metadata } from "next";

export const metadata: Metadata = {
  metadataBase: new URL(process.env.NEXT_PUBLIC_APP_URL!),
  title: {
    default: "MyApp",
    template: "%s | MyApp",
  },
  description: "Default description",
};
```

### 3. Replace per-page `<NextSeo />`

```typescript
// Before
<NextSeo
  title="Pricing"
  description="Simple, transparent pricing."
  canonical="https://yourdomain.com/pricing"
/>
```

```typescript
// After
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Pricing",
  description: "Simple, transparent pricing.",
  alternates: { canonical: "/pricing" },
};
```

### 4. Replace JSON-LD helpers with inline JSON-LD

```typescript
import type { Article, WithContext } from "schema-dts";

const schema: WithContext<Article> = {
  "@context": "https://schema.org",
  "@type": "Article",
  headline: post.title,
  description: post.excerpt,
  author: {
    "@type": "Person",
    name: post.authorName,
  },
};
```

### 5. Remove the dependency

```bash
rg -n "next-seo|NextSeo|DefaultSeo" src --type tsx --type ts
npm uninstall next-seo
```

---

## Migrating from `next/head` to App Router metadata

### Before

```typescript
import Head from "next/head";

export default function Page() {
  return (
    <>
      <Head>
        <title>Page Title</title>
        <meta name="description" content="Description" />
        <link rel="canonical" href="https://yourdomain.com/page" />
      </Head>
      <main />
    </>
  );
}
```

### After

```typescript
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Page Title",
  description: "Description",
  alternates: {
    canonical: "/page",
  },
};

export default function Page() {
  return <main />;
}
```

---

## Migrating dynamic metadata from `getServerSideProps`

```typescript
// Before
export async function getServerSideProps({ params }) {
  const post = await fetchPost(params.slug);
  return { props: { post } };
}
```

```typescript
// After
import { cache } from "react";
import type { Metadata } from "next";

const getPost = cache(async (slug: string) => fetchPost(slug));

export async function generateMetadata({
  params,
}: {
  params: Promise<{ slug: string }>;
}): Promise<Metadata> {
  const { slug } = await params;
  const post = await getPost(slug);

  return {
    title: post.title,
    description: post.excerpt,
  };
}

export default async function Page({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const post = await getPost(slug);
  return <article>{post.content}</article>;
}
```

---

## Migrating from `next-sitemap` to built-in metadata routes

### Before

```javascript
module.exports = {
  siteUrl: "https://yourdomain.com",
  generateRobotsTxt: true,
  exclude: ["/dashboard/*"],
};
```

### After

```typescript
import type { MetadataRoute } from "next";

export default function sitemap(): MetadataRoute.Sitemap {
  return [
    { url: "https://yourdomain.com", lastModified: new Date() },
    { url: "https://yourdomain.com/pricing", lastModified: new Date() },
  ];
}
```

```typescript
import type { MetadataRoute } from "next";

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [{ userAgent: "*", allow: "/", disallow: ["/api/private/"] }],
    sitemap: "https://yourdomain.com/sitemap.xml",
  };
}
```

**Next.js 16 note:** when you use `generateSitemaps()`, the `id` param is now a promise.

---

## Migrating to file-based metadata images

If you previously stored hard-coded OG image URLs in metadata, move the generation into `opengraph-image.tsx` and optionally `twitter-image.tsx`.

Benefits:
- cleaner per-route metadata
- file-based metadata priority
- easier route-local previews

---

## Verification After Migration

```bash
# 1. No legacy imports remain
rg -n "next-seo|NextSeo|DefaultSeo|next/head" src --type tsx --type ts

# 2. Type-check passes
npm run type-check

# 3. Build succeeds
npm run build

# 4. Metadata is visible on key pages
curl -s http://localhost:3000 | rg "<title|canonical|og:|twitter:"
curl -s http://localhost:3000/pricing | rg "<title|canonical|og:|twitter:"

# 5. Native metadata routes respond
curl -s http://localhost:3000/robots.txt
curl -s http://localhost:3000/sitemap.xml | head -40
```
