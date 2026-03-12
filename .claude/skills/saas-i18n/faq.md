# i18n FAQ

---

## Q1: Is it safe to chain next-intl with the existing Supabase auth proxy?

**Yes, but order and redirect handling are critical.**

The routing and auth layers must run in a specific sequence:

1. next-intl runs first in `src/proxy.ts` on Next.js 16 (or `src/middleware.ts` on Next.js 15 and older)
2. It handles locale detection and redirects (e.g., `/dashboard` → `/ko/dashboard`)
3. If next-intl issued a redirect, return it immediately without running auth logic
4. Supabase session refresh runs second on non-redirect requests
5. Auth route guards run last, using the locale-stripped path

The most common mistake is running auth logic on redirect responses from next-intl, which causes redirect loops. The fix:

```typescript
const intlResponse = intlMiddleware(request);

// Return immediately if next-intl wants to redirect
if (intlResponse.status === 307 || intlResponse.status === 308 ||
    intlResponse.headers.has('location')) {
  return intlResponse;
}

// Only run auth logic on non-redirect responses
const { user, supabaseResponse } = await updateSession(request);
```

Also ensure the Supabase `updateSession` response cookies are propagated — do not create a new `NextResponse.next()` after calling `updateSession`, as that loses the refreshed session cookies.

---

## Q2: How does locale routing affect SEO? Do I need to do anything special?

**Yes — add hreflang and canonical tags.** Without them, Google may see `/ko/dashboard` and `/en/dashboard` as duplicate content.

The correct SEO setup for i18n pages:

```typescript
// In each page's generateMetadata
export async function generateMetadata({ params }: Props) {
  const { locale } = await params;
  const baseUrl = 'https://yourdomain.com';

  return {
    alternates: {
      // Canonical points to the current locale version
      canonical: `${baseUrl}/${locale}`,
      // hreflang tells Google about all language versions
      languages: {
        'ko': `${baseUrl}/ko`,
        'en': `${baseUrl}/en`,
        'x-default': `${baseUrl}/ko`,  // Default for unmatched languages
      },
    },
  };
}
```

This generates:
```html
<link rel="canonical" href="https://yourdomain.com/ko" />
<link rel="alternate" hreflang="ko" href="https://yourdomain.com/ko" />
<link rel="alternate" hreflang="en" href="https://yourdomain.com/en" />
<link rel="alternate" hreflang="x-default" href="https://yourdomain.com/ko" />
```

Also set `<html lang={locale}>` in your `[locale]/layout.tsx` — this is automatic with the locale layout approach.

For sitemaps, include all locale URLs:
```typescript
// app/sitemap.ts
export default function sitemap() {
  const locales = ['ko', 'en'];
  const routes = ['', '/dashboard', '/pricing'];

  return locales.flatMap(locale =>
    routes.map(route => ({
      url: `https://yourdomain.com/${locale}${route}`,
      lastModified: new Date(),
      changeFrequency: 'weekly' as const,
      priority: route === '' ? 1 : 0.8,
    }))
  );
}
```

---

## Q3: Where should I store the user's locale preference?

For this boilerplate, the safest pattern is:

1. Use `NEXT_LOCALE` for anonymous visitors and instant client-side persistence.
2. Persist the signed-in user's durable preference in Prisma, e.g. `userSettings.locale`.
3. Mirror the same value into Supabase user metadata only if other services outside the app shell need it.

This split keeps routing fast while making the preference available to billing emails, background jobs, or admin tooling.

```typescript
await prisma.userSettings.upsert({
  where: { userId: user.id },
  update: { locale },
  create: { userId: user.id, locale },
});

await supabase.auth.updateUser({
  data: { localePreference: locale },
});
```

---

## Q4: How do I do AI-powered translation for new strings?

**Use Claude or GPT-4 with a structured prompt against your message files.**

The recommended workflow:

```bash
# Step 1: Add new keys to Korean source (ko.json)
# Step 2: Find missing keys in English
node -e "
const ko = require('./messages/ko.json');
const en = require('./messages/en.json');
function findMissing(a, b, prefix = '') {
  const missing = {};
  for (const k of Object.keys(a)) {
    const path = prefix ? prefix + '.' + k : k;
    if (typeof a[k] === 'object') {
      const sub = findMissing(a[k], b[k] || {}, path);
      if (Object.keys(sub).length) missing[k] = sub;
    } else if (!b[k]) {
      missing[k] = a[k];
    }
  }
  return missing;
}
console.log(JSON.stringify(findMissing(ko, en), null, 2));
" > /tmp/missing-translations.json

# Step 3: Translate missing keys with Claude
cat /tmp/missing-translations.json | \
  claude "Translate all JSON values from Korean to English.
  Rules:
  - Preserve JSON structure exactly
  - Preserve ICU placeholders like {name}, {count} unchanged
  - Keep technical terms like 'Starter', 'Pro' as-is
  - Match the tone of SaaS product UI text (clear, professional)
  Return only valid JSON."
```

**For bulk initial translation:**
```bash
# Translate entire ko.json to en.json in one shot
cat messages/ko.json | \
  claude "Translate this Next.js i18n message file from Korean to English.
  Preserve all JSON keys, structure, and ICU placeholders like {name}.
  Return only the translated JSON, no explanation." \
  > messages/en.json
```

**Cost estimate:** A typical 200-key SaaS message file translates for under $0.05 using Claude's API pricing.

**What to manually review after AI translation:**
- Authentication error messages (security-critical)
- Billing/subscription text (legal implications)
- Brand-specific terms and product names
- Pluralization rules — AI may not always get them right for all target languages

---

## Q5: How do I detect hardcoded strings I forgot to extract?

**Use ripgrep to scan for Korean characters and common hardcoded patterns.**

```bash
# Find Korean characters in TypeScript/TSX source files
rg -n '[가-힣]' src --type ts

# Also find string literals in JSX that look like UI text
# (catches English hardcoding too)
rg -n 'className=.*>[A-Z][a-z]' src --type ts

# Find text in JSX return statements (heuristic — review manually)
rg -n '>[가-힣A-Za-z][가-힣A-Za-z\s]{4,}</' src --type ts
```

**Expected false positives to ignore:**
- Comments in Korean
- `// TODO:` and similar developer notes
- String values in Prisma schema or configuration files
- Test fixture data

**Automate this check in CI:**
```yaml
# .github/workflows/i18n-check.yml
- name: Check for hardcoded Korean strings
  run: |
    FOUND=$(rg '[가-힣]' src --type ts -l)
    if [ -n "$FOUND" ]; then
      echo "Hardcoded Korean strings found in:"
      echo "$FOUND"
      exit 1
    fi
```

**VS Code extension:** The "i18n Ally" extension highlights hardcoded strings in the editor and can auto-extract them to message files.

---

## Q6: How do I support RTL languages like Arabic or Hebrew?

**RTL support requires changes at the CSS/layout level — next-intl handles the locale, but you must handle the direction.**

### Step 1: Add RTL locale

```typescript
// src/i18n/routing.ts
export const routing = defineRouting({
  locales: ['ko', 'en', 'ar'],
  defaultLocale: 'ko',
  localePrefix: 'always',
});
```

### Step 2: Set dir attribute in locale layout

```typescript
// src/app/[locale]/layout.tsx
const RTL_LOCALES = ['ar', 'he', 'fa', 'ur'];

export default async function LocaleLayout({ children, params }: Props) {
  const { locale } = await params;
  const dir = RTL_LOCALES.includes(locale) ? 'rtl' : 'ltr';

  return (
    <html lang={locale} dir={dir}>
      <body>{children}</body>
    </html>
  );
}
```

### Step 3: Use logical CSS properties in Tailwind

Replace physical properties with logical equivalents:
```html
<!-- Before (breaks in RTL) -->
<div class="ml-4 pl-4 border-l text-left">

<!-- After (works in both LTR and RTL) -->
<div class="ms-4 ps-4 border-s text-start">
```

Tailwind v3 supports logical properties: `ms-` (margin-start), `me-` (margin-end), `ps-`, `pe-`, `border-s`, `border-e`, `rounded-s-`, `rounded-e-`.

### Step 4: Test RTL layout

```bash
# Add Arabic to locales, create messages/ar.json
# Visit http://localhost:3000/ar
# Check that layout mirrors correctly
```

**shadcn/ui components:** Most shadcn/ui components are RTL-compatible when you use logical CSS properties. The `Sheet` and `Dialog` components may need `dir` prop adjustments.

---

## Q7: Does i18n affect the existing rate limiting setup?

**No — the Upstash rate limiter uses user ID or IP as the identifier, not the locale.**

The rate limiting in `src/lib/rate-limit.ts` calls `checkRateLimit(identifier, preset)` where `identifier` is typically the user's Supabase ID or IP address. Locale has no effect.

The only thing to verify after i18n setup: ensure Server Actions that call `checkRateLimit` still correctly extract the user identifier. Since Server Actions use `requireAuth()` which reads the Supabase session (not the URL), they are unaffected by locale routing.

---

## Q8: Can I use next-intl without the [locale] URL segment (cookie-based locale)?

**Yes — next-intl supports cookie-based locale detection without URL prefixes.**

```typescript
// src/i18n/routing.ts — no URL prefix
export const routing = defineRouting({
  locales: ['ko', 'en'],
  defaultLocale: 'ko',
  localePrefix: 'never',  // Never add /ko/ or /en/ to URLs
});
```

With `localePrefix: 'never'`, locale is stored in a cookie and URLs remain the same for all languages (e.g., `/dashboard` for both Korean and English users).

**Trade-offs:**
- Simpler URL structure, no `[locale]` segment needed
- No locale-specific URL sharing (sharing a link always shows the receiver's browser locale)
- Weaker SEO — search engines cannot index separate locale versions
- Auth middleware is simpler — no locale stripping needed

**Recommendation:** Use `localePrefix: 'always'` for public pages and landing pages (better SEO), but consider `'as-needed'` for the dashboard (default locale without prefix, others with prefix).
