# SEO Setup Guide

This guide walks through the recommended implementation order for SEO in the boilerplate. Each step is independently useful, but the first five should be considered the baseline.

---

## Step 0: Audit the Current State

```bash
rg -n "export const metadata|generateMetadata" src/app --type tsx --type ts
rg --files src/app | rg "sitemap|robots|opengraph-image|twitter-image|manifest"
rg -n "application/ld\\+json|schema-dts" src --type tsx --type ts
```

Run `npm run type-check` before and after each batch of changes.

---

## Step 1: Add Root Metadata

Add a strong default metadata baseline in `src/app/layout.tsx`.

```typescript
import type { Metadata } from "next";

const APP_URL = process.env.NEXT_PUBLIC_APP_URL ?? "https://yourdomain.com";

export const metadata: Metadata = {
  metadataBase: new URL(APP_URL),
  title: {
    default: "MyApp | SaaS Platform",
    template: "%s | MyApp",
  },
  description:
    "MyApp helps teams launch faster with billing, auth, analytics, and production-ready SEO.",
  manifest: "/site.webmanifest",
  openGraph: {
    type: "website",
    siteName: "MyApp",
    url: "/",
  },
  twitter: {
    card: "summary_large_image",
    creator: "@myapp",
  },
  robots: {
    index: true,
    follow: true,
  },
  verification: {
    google: process.env.GOOGLE_SITE_VERIFICATION,
  },
};
```

**Verify**

```bash
npm run type-check
npm run build
```

---

## Step 2: Add Metadata to Public Pages

Start with the landing page, pricing page, docs index, and blog index.

```typescript
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Pricing",
  description: "Simple, transparent pricing for growing teams.",
  alternates: { canonical: "/pricing" },
};
```

For dynamic content, move metadata into `generateMetadata()` and keep the page itself server-rendered.

---

## Step 3: Add `noindex` to Crawlable Utility Routes

Use this for routes like sign-in, sign-up, reset password, invite acceptance, or waitlist confirmation pages.

```typescript
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Sign In",
  robots: {
    index: false,
    follow: false,
    googleBot: {
      index: false,
      follow: false,
    },
  },
};
```

**Important:** do not block these same URLs in `robots.txt`, or crawlers may never see the `noindex`.

---

## Step 4: Protect Private Dashboard Routes

For dashboard, settings, and billing pages:

1. require auth first
2. keep the routes out of the sitemap
3. optionally add layout-level `noindex` if the route still renders HTML shells

```typescript
import type { Metadata } from "next";

export const metadata: Metadata = {
  robots: {
    index: false,
    follow: false,
  },
};
```

This is a second layer, not a replacement for actual auth.

---

## Step 5: Create Social Preview Images

Create `src/app/opengraph-image.tsx` and `src/app/twitter-image.tsx`.

```typescript
import { ImageResponse } from "next/og";

export const alt = "MyApp social preview";
export const size = { width: 1200, height: 630 };
export const contentType = "image/png";

export default function Image() {
  return new ImageResponse(
    (
      <div
        style={{
          width: "100%",
          height: "100%",
          display: "flex",
          alignItems: "center",
          justifyContent: "center",
          background: "#0f172a",
          color: "white",
          fontSize: 64,
          fontWeight: 800,
        }}
      >
        MyApp
      </div>
    ),
    size
  );
}
```

```typescript
export { alt, contentType, default, size } from "./opengraph-image";
```

**Recommendation:** use `1200x630` as the safest cross-platform default.

---

## Step 6: Add a Sitemap

Create `src/app/sitemap.ts` using Prisma 6 for dynamic URLs.

```typescript
import type { MetadataRoute } from "next";
import { prisma } from "@/lib/prisma";

const APP_URL = process.env.NEXT_PUBLIC_APP_URL ?? "https://yourdomain.com";

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await prisma.post.findMany({
    where: { published: true },
    select: { slug: true, updatedAt: true },
  });

  return [
    { url: APP_URL, lastModified: new Date(), priority: 1 },
    { url: `${APP_URL}/pricing`, lastModified: new Date(), priority: 0.9 },
    ...posts.map((post) => ({
      url: `${APP_URL}/blog/${post.slug}`,
      lastModified: post.updatedAt,
      priority: 0.7,
    })),
  ];
}
```

Do not include dashboard, billing, settings, sign-in, sign-up, or other non-public URLs.

If the site grows past normal sitemap sizes, switch to `generateSitemaps()`.

---

## Step 7: Add `robots.ts`

Use `robots.ts` for crawl policy, not deindexing.

```typescript
import type { MetadataRoute } from "next";

const APP_URL = process.env.NEXT_PUBLIC_APP_URL ?? "https://yourdomain.com";

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [
      {
        userAgent: "*",
        allow: "/",
        disallow: ["/api/private/", "/api/internal/"],
      },
    ],
    sitemap: `${APP_URL}/sitemap.xml`,
  };
}
```

Avoid broad `Disallow` rules for pages that should instead be handled with `noindex`.

---

## Step 8: Add Structured Data

Use JSON-LD with `schema-dts` types.

```typescript
import type {
  SoftwareApplication,
  WithContext,
} from "schema-dts";

const schema: WithContext<SoftwareApplication> = {
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  name: "MyApp",
  applicationCategory: "BusinessApplication",
  operatingSystem: "Web",
};
```

Inject it in a Server Component:

```typescript
<script
  type="application/ld+json"
  dangerouslySetInnerHTML={{ __html: JSON.stringify(schema) }}
/>
```

---

## Step 9: Add Search Console and Bing Verification

Add verification codes in root metadata:

```typescript
verification: {
  google: process.env.GOOGLE_SITE_VERIFICATION,
  other: {
    "msvalidate.01": process.env.BING_SITE_VERIFICATION ?? "",
  },
}
```

Then:

1. add the domain in Google Search Console
2. add the domain in Bing Webmaster Tools
3. submit `https://yourdomain.com/sitemap.xml`

---

## Step 10: Add Real User Monitoring

If deployed on Vercel:

```bash
npm install @vercel/analytics @vercel/speed-insights
```

```typescript
import { Analytics } from "@vercel/analytics/react";
import { SpeedInsights } from "@vercel/speed-insights/next";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        {children}
        <Analytics />
        <SpeedInsights />
      </body>
    </html>
  );
}
```

Use Speed Insights for CWV performance and Web Analytics for marketing traffic and events.

---

## Final Verification

```bash
npm run type-check
npm run build
curl -s http://localhost:3000 | rg "<title|canonical|og:|twitter:"
curl -s http://localhost:3000/sitemap.xml | head -40
curl -s http://localhost:3000/robots.txt
```

External checks:
- Schema validator: https://validator.schema.org/
- Rich Results Test: https://search.google.com/test/rich-results
- Search Console URL Inspection for indexing confirmation
