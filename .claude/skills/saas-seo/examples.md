# SEO Code Examples

Production-ready examples for Next.js 16 App Router. These snippets use TypeScript-first patterns and align with Prisma 6 and Supabase-based boilerplates.

---

## Root Layout Metadata (`src/app/layout.tsx`)

```typescript
import type { Metadata } from "next";

const APP_URL = process.env.NEXT_PUBLIC_APP_URL ?? "https://yourdomain.com";

export const metadata: Metadata = {
  metadataBase: new URL(APP_URL),
  applicationName: "MyApp",
  title: {
    default: "MyApp | SaaS Platform",
    template: "%s | MyApp",
  },
  description:
    "MyApp helps teams ship faster with billing, auth, analytics, and search-ready marketing pages.",
  manifest: "/site.webmanifest",
  alternates: {
    canonical: "/",
  },
  openGraph: {
    type: "website",
    siteName: "MyApp",
    url: "/",
    title: "MyApp | SaaS Platform",
    description:
      "MyApp helps teams ship faster with billing, auth, analytics, and search-ready marketing pages.",
    images: [
      {
        url: "/opengraph-image",
        width: 1200,
        height: 630,
        alt: "MyApp social preview",
      },
    ],
  },
  twitter: {
    card: "summary_large_image",
    creator: "@myapp",
    images: ["/twitter-image"],
  },
  robots: {
    index: true,
    follow: true,
  },
  verification: {
    google: process.env.GOOGLE_SITE_VERIFICATION,
    other: {
      "msvalidate.01": process.env.BING_SITE_VERIFICATION ?? "",
    },
  },
};
```

---

## Public Landing Page Metadata (`src/app/page.tsx`)

```typescript
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Start Building Faster",
  description:
    "Launch your SaaS on Next.js 16 with Prisma, Supabase auth, billing, analytics, and production-ready SEO.",
  alternates: {
    canonical: "/",
  },
  openGraph: {
    title: "MyApp | Start Building Faster",
    description:
      "Launch your SaaS on Next.js 16 with Prisma, Supabase auth, billing, analytics, and production-ready SEO.",
    url: "/",
  },
};

export default function HomePage() {
  return <main>{/* marketing content */}</main>;
}
```

---

## Dynamic Metadata with Prisma 6 and Supabase Storage

Use Prisma for content records and Supabase Storage for public social assets.

```typescript
// src/app/blog/[slug]/page.tsx
import type { Metadata, ResolvingMetadata } from "next";
import { notFound } from "next/navigation";
import { cache } from "react";
import { createClient as createSupabaseClient } from "@supabase/supabase-js";
import { prisma } from "@/lib/prisma";

const getPost = cache(async (slug: string) => {
  return prisma.post.findFirst({
    where: { slug, published: true },
    select: {
      slug: true,
      title: true,
      excerpt: true,
      updatedAt: true,
      createdAt: true,
      authorName: true,
      socialImagePath: true,
    },
  });
});

const publicAssets = createSupabaseClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
);

type PageProps = {
  params: Promise<{ slug: string }>;
};

export async function generateMetadata(
  { params }: PageProps,
  parent: ResolvingMetadata
): Promise<Metadata> {
  const { slug } = await params;
  const post = await getPost(slug);

  if (!post) {
    return {
      title: "Post Not Found",
      robots: { index: false, follow: false },
    };
  }

  const supabaseImage =
    post.socialImagePath
      ? publicAssets.storage
          .from("public-og")
          .getPublicUrl(post.socialImagePath).data.publicUrl
      : null;

  const previousImages = (await parent).openGraph?.images ?? [];

  return {
    title: post.title,
    description: post.excerpt,
    alternates: {
      canonical: `/blog/${post.slug}`,
    },
    openGraph: {
      type: "article",
      title: post.title,
      description: post.excerpt,
      url: `/blog/${post.slug}`,
      publishedTime: post.createdAt.toISOString(),
      modifiedTime: post.updatedAt.toISOString(),
      authors: [post.authorName],
      images: [
        supabaseImage
          ? {
              url: supabaseImage,
              width: 1200,
              height: 630,
              alt: post.title,
            }
          : {
              url: `/blog/${post.slug}/opengraph-image`,
              width: 1200,
              height: 630,
              alt: post.title,
            },
        ...previousImages,
      ],
    },
    twitter: {
      card: "summary_large_image",
      title: post.title,
      description: post.excerpt,
      images: [supabaseImage ?? `/blog/${post.slug}/twitter-image`],
    },
  };
}

export default async function BlogPostPage({ params }: PageProps) {
  const { slug } = await params;
  const post = await getPost(slug);

  if (!post) {
    notFound();
  }

  return <article>{/* page content */}</article>;
}
```

---

## Default OG Image (`src/app/opengraph-image.tsx`)

```typescript
import { ImageResponse } from "next/og";

export const alt = "MyApp social preview";
export const size = {
  width: 1200,
  height: 630,
};
export const contentType = "image/png";

export default function Image() {
  return new ImageResponse(
    (
      <div
        style={{
          width: "100%",
          height: "100%",
          display: "flex",
          flexDirection: "column",
          justifyContent: "space-between",
          background:
            "linear-gradient(135deg, #0f172a 0%, #1e293b 45%, #0ea5e9 100%)",
          color: "white",
          padding: 72,
        }}
      >
        <div style={{ fontSize: 28, opacity: 0.85 }}>Next.js 16 SaaS Boilerplate</div>
        <div style={{ display: "flex", flexDirection: "column", gap: 20 }}>
          <div style={{ fontSize: 72, fontWeight: 800, lineHeight: 1.05 }}>
            MyApp
          </div>
          <div style={{ fontSize: 30, maxWidth: 860, opacity: 0.9 }}>
            Launch faster with Prisma 6, Supabase auth, billing, analytics, and
            production-ready SEO.
          </div>
        </div>
        <div style={{ fontSize: 22, opacity: 0.8 }}>myapp.com</div>
      </div>
    ),
    size
  );
}
```

---

## Twitter / X Image (`src/app/twitter-image.tsx`)

```typescript
export { alt, contentType, default, size } from "./opengraph-image";
```

Next.js supports a dedicated `twitter-image.tsx` route, even if you intentionally keep it identical to `opengraph-image.tsx`.

---

## Dynamic OG Image (`src/app/blog/[slug]/opengraph-image.tsx`)

```typescript
import { ImageResponse } from "next/og";
import { cache } from "react";
import { prisma } from "@/lib/prisma";

export const alt = "Blog post preview";
export const size = { width: 1200, height: 630 };
export const contentType = "image/png";

const getPost = cache(async (slug: string) => {
  return prisma.post.findFirst({
    where: { slug, published: true },
    select: {
      title: true,
      excerpt: true,
      authorName: true,
      updatedAt: true,
    },
  });
});

type ImageProps = {
  params: Promise<{ slug: string }>;
};

export default async function Image({ params }: ImageProps) {
  const { slug } = await params;
  const post = await getPost(slug);

  const title = post?.title ?? "MyApp Blog";
  const excerpt = post?.excerpt ?? "Engineering, growth, and product lessons.";
  const author = post?.authorName ?? "MyApp Team";

  return new ImageResponse(
    (
      <div
        style={{
          width: "100%",
          height: "100%",
          display: "flex",
          flexDirection: "column",
          justifyContent: "space-between",
          background: "#ffffff",
          color: "#0f172a",
          padding: 72,
          borderBottom: "20px solid #0ea5e9",
        }}
      >
        <div style={{ fontSize: 22, color: "#475569" }}>MyApp Blog</div>
        <div style={{ display: "flex", flexDirection: "column", gap: 24 }}>
          <div
            style={{
              fontSize: title.length > 70 ? 48 : 60,
              fontWeight: 800,
              lineHeight: 1.08,
            }}
          >
            {title}
          </div>
          <div style={{ fontSize: 26, color: "#334155", maxWidth: 900 }}>
            {excerpt}
          </div>
        </div>
        <div style={{ fontSize: 22, color: "#64748b" }}>By {author}</div>
      </div>
    ),
    size
  );
}
```

---

## Sitemap with Prisma 6 (`src/app/sitemap.ts`)

```typescript
import type { MetadataRoute } from "next";
import { prisma } from "@/lib/prisma";

const APP_URL = process.env.NEXT_PUBLIC_APP_URL ?? "https://yourdomain.com";

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await prisma.post.findMany({
    where: { published: true },
    select: { slug: true, updatedAt: true },
    orderBy: { updatedAt: "desc" },
  });

  return [
    {
      url: APP_URL,
      lastModified: new Date(),
      changeFrequency: "weekly",
      priority: 1,
    },
    {
      url: `${APP_URL}/pricing`,
      lastModified: new Date(),
      changeFrequency: "monthly",
      priority: 0.9,
    },
    {
      url: `${APP_URL}/blog`,
      lastModified: new Date(),
      changeFrequency: "daily",
      priority: 0.8,
    },
    ...posts.map((post) => ({
      url: `${APP_URL}/blog/${post.slug}`,
      lastModified: post.updatedAt,
      changeFrequency: "monthly" as const,
      priority: 0.7,
    })),
  ];
}
```

---

## Large Sitemaps with `generateSitemaps()` (Next.js 16 note)

In Next.js 16, the generated sitemap `id` arrives as a promise.

```typescript
// src/app/blog/sitemap.ts
import type { MetadataRoute } from "next";
import { prisma } from "@/lib/prisma";

const APP_URL = process.env.NEXT_PUBLIC_APP_URL ?? "https://yourdomain.com";
const PAGE_SIZE = 50_000;

export async function generateSitemaps() {
  const total = await prisma.post.count({ where: { published: true } });
  const pages = Math.max(1, Math.ceil(total / PAGE_SIZE));

  return Array.from({ length: pages }, (_, id) => ({ id }));
}

export default async function sitemap({
  id,
}: {
  id: Promise<number>;
}): Promise<MetadataRoute.Sitemap> {
  const page = await id;

  const posts = await prisma.post.findMany({
    where: { published: true },
    select: { slug: true, updatedAt: true },
    orderBy: { updatedAt: "desc" },
    skip: page * PAGE_SIZE,
    take: PAGE_SIZE,
  });

  return posts.map((post) => ({
    url: `${APP_URL}/blog/${post.slug}`,
    lastModified: post.updatedAt,
  }));
}
```

---

## Robots Policy (`src/app/robots.ts`)

Use `robots.ts` for crawl management, not for deindexing pages that rely on `noindex`.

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

---

## `noindex` for Utility Routes

```typescript
// src/app/(auth)/sign-in/page.tsx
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

For truly private dashboard routes, rely on auth and redirects first. Add `noindex` to layouts that render crawlable HTML, but do not block the same path in `robots.txt` if you want crawlers to see the `noindex` directive.

---

## JSON-LD with `schema-dts`

```typescript
import type {
  Offer,
  SoftwareApplication,
  WithContext,
} from "schema-dts";

const starterOffer: Offer = {
  "@type": "Offer",
  name: "Starter",
  price: "29",
  priceCurrency: "USD",
  availability: "https://schema.org/InStock",
};

const appSchema: WithContext<SoftwareApplication> = {
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  name: "MyApp",
  applicationCategory: "BusinessApplication",
  operatingSystem: "Web",
  offers: starterOffer,
};

export function StructuredData() {
  return (
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{ __html: JSON.stringify(appSchema) }}
    />
  );
}
```
