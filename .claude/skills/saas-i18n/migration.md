# i18n Migration Guide

How to migrate from other i18n setups to next-intl, how to move from `middleware.ts` to `proxy.ts` on Next.js 16, and how to add new locales to an existing setup.

---

## Migrating from react-intl to next-intl

Before you begin: if the app is upgrading to Next.js 16 at the same time, plan the file-convention change to `src/proxy.ts` as part of the rollout. This avoids having to re-test auth routing twice.

### 1. Assess Current Setup

```bash
# Find all react-intl usage
rg -l "react-intl|intl.formatMessage|FormattedMessage|IntlProvider" src

# Count message definitions
rg -c "defaultMessage" src --type ts
```

### 2. Convert Message Format

react-intl uses ICU MessageFormat in JS/TS source:
```typescript
// react-intl (messages defined inline or in flat objects)
intl.formatMessage({ id: 'auth.signIn', defaultMessage: 'Sign In' })
<FormattedMessage id="dashboard.title" defaultMessage="Dashboard" />
```

next-intl uses JSON files with nested keys:
```json
// messages/en.json
{
  "auth": { "signIn": "Sign In" },
  "dashboard": { "title": "Dashboard" }
}
```

**Conversion script (run in project root):**
```bash
# Extract all message IDs from react-intl source
rg -o 'id: ["\x27]([^"\x27]+)["\x27]' src --replace '$1' | \
  sort -u > /tmp/message-ids.txt

echo "Found $(wc -l < /tmp/message-ids.txt) unique message IDs"
cat /tmp/message-ids.txt
```

Then manually group flat IDs into nested JSON structure:
- `auth.signIn` → `{ "auth": { "signIn": "..." } }`
- `dashboard.title` → `{ "dashboard": { "title": "..." } }`

### 3. Replace IntlProvider

```typescript
// Before (react-intl)
import { IntlProvider } from 'react-intl';

<IntlProvider messages={messages} locale={locale}>
  {children}
</IntlProvider>
```

```typescript
// After (next-intl)
import { NextIntlClientProvider } from 'next-intl';
import { getMessages } from 'next-intl/server';

const messages = await getMessages();
<NextIntlClientProvider messages={messages}>
  {children}
</NextIntlClientProvider>
```

### 4. Replace formatMessage and FormattedMessage

```typescript
// Before (react-intl Client Component)
import { useIntl } from 'react-intl';
const intl = useIntl();
const label = intl.formatMessage({ id: 'auth.signIn' });
```

```typescript
// After (next-intl Client Component)
import { useTranslations } from 'next-intl';
const t = useTranslations('auth');
const label = t('signIn');
```

```typescript
// Before (react-intl JSX)
<FormattedMessage id="dashboard.title" />
```

```typescript
// After (next-intl)
const t = useTranslations('dashboard');
<span>{t('title')}</span>
```

### 5. Replace FormattedNumber and FormattedDate

```typescript
// Before (react-intl)
import { FormattedNumber, FormattedDate } from 'react-intl';
<FormattedNumber value={1234.56} style="currency" currency="USD" />
<FormattedDate value={new Date()} year="numeric" month="long" />
```

```typescript
// After (next-intl)
import { useFormatter } from 'next-intl';
const format = useFormatter();
format.number(1234.56, { style: 'currency', currency: 'USD' })
format.dateTime(new Date(), { year: 'numeric', month: 'long' })
```

### 6. Remove react-intl

```bash
npm uninstall react-intl @formatjs/intl-unified-numberformat
```

---

## Migrating from next-international to next-intl

### 1. Assess Current Setup

```bash
rg -l "next-international" src
rg -l "createI18n\|createI18nClient" src
```

### 2. Convert TypeScript Message Objects to JSON

```typescript
// Before (next-international) — TypeScript object
// src/locales/ko.ts
export default {
  auth: {
    signIn: '로그인',
    signUp: '회원가입',
  },
} as const;
```

```json
// After (next-intl) — JSON file
// messages/ko.json
{
  "auth": {
    "signIn": "로그인",
    "signUp": "회원가입"
  }
}
```

### 3. Replace createI18n / createI18nClient

```typescript
// Before (next-international)
import { createI18n } from 'next-international/server';
const { getI18n } = createI18n({ ko: () => import('./locales/ko') });
const i18n = await getI18n();
i18n('auth.signIn');
```

```typescript
// After (next-intl)
import { getTranslations } from 'next-intl/server';
const t = await getTranslations('auth');
t('signIn');
```

### 4. Remove next-international

```bash
npm uninstall next-international
```

---

## Migrating from `middleware.ts` to `proxy.ts` on Next.js 16

### 1. Rename the entrypoint

```bash
git mv src/middleware.ts src/proxy.ts
```

### 2. Update the exported function name

```typescript
// Before
export async function middleware(request: NextRequest) {
  // ...
}

// After
export default async function proxy(request: NextRequest) {
  // ...
}
```

### 3. Re-run auth and locale smoke tests

```bash
npm run type-check
npm run lint
npm run dev
open http://localhost:3000/dashboard
open http://localhost:3000/en/sign-in
```

If redirects or auth refresh break after the rename, the problem is almost always route matching or a stale import path inside the proxy module.

---

## Adding a New Locale to an Existing next-intl Setup

### Step 1: Create message file

```bash
cp messages/en.json messages/ja.json
# Edit messages/ja.json with Japanese translations
```

### Step 2: Update routing.ts

```typescript
// src/i18n/routing.ts
export const routing = defineRouting({
  locales: ['ko', 'en', 'ja'],  // Add 'ja'
  defaultLocale: 'ko',
  localePrefix: 'always',
});
```

### Step 3: Verify type augmentation (if used)

If you have `src/types/next-intl.d.ts` with `AppConfig`, no change needed — it reads from the base locale file.

### Step 4: Update proxy locale list

If you have any hardcoded locale arrays in `src/proxy.ts` or `src/middleware.ts`, update them:
```typescript
// If you have explicit locale array (should come from routing, but verify)
const locales = ['ko', 'en', 'ja'];
```

### Step 5: Update SEO alternates

```typescript
// In generateMetadata, add the new locale
alternates: {
  languages: {
    ko: 'https://yourdomain.com/ko',
    en: 'https://yourdomain.com/en',
    ja: 'https://yourdomain.com/ja',  // New
  },
},
```

### Step 6: Update sitemap (if using next-sitemap)

```javascript
// next-sitemap.config.js — add ja to alternateRefs
alternateRefs: [
  { href: 'https://yourdomain.com/ko', hreflang: 'ko' },
  { href: 'https://yourdomain.com/en', hreflang: 'en' },
  { href: 'https://yourdomain.com/ja', hreflang: 'ja' },
],
```

### Step 7: Test new locale

```bash
npm run dev
open http://localhost:3000/ja
open http://localhost:3000/ja/dashboard
```

---

## Converting Message Formats

### Flat keys → Nested JSON

If existing messages use dot-notation flat keys:
```json
// Before (flat)
{
  "auth.signIn": "로그인",
  "auth.signUp": "회원가입",
  "dashboard.title": "대시보드"
}
```

```json
// After (nested, required by next-intl)
{
  "auth": {
    "signIn": "로그인",
    "signUp": "회원가입"
  },
  "dashboard": {
    "title": "대시보드"
  }
}
```

**Conversion script:**
```javascript
// scripts/flatten-to-nested.mjs
import { readFileSync, writeFileSync } from 'fs';

const flat = JSON.parse(readFileSync('messages/ko-flat.json', 'utf8'));
const nested = {};

for (const [key, value] of Object.entries(flat)) {
  const parts = key.split('.');
  let current = nested;
  for (let i = 0; i < parts.length - 1; i++) {
    current[parts[i]] = current[parts[i]] || {};
    current = current[parts[i]];
  }
  current[parts[parts.length - 1]] = value;
}

writeFileSync('messages/ko.json', JSON.stringify(nested, null, 2));
console.log('Converted', Object.keys(flat).length, 'keys');
```

```bash
node scripts/flatten-to-nested.mjs
```

### ICU Placeholder Format

Both react-intl and next-intl use ICU MessageFormat — placeholders are compatible:
```
// Same in both libraries
"welcome": "Welcome, {name}!"
"items": "You have {count, plural, =0 {no items} one {# item} other {# items}}"
```

No conversion needed for placeholder syntax.

---

## Verifying Migration Completeness

```bash
# 1. No remaining old library imports
rg "from 'react-intl'" src
rg "from 'next-international'" src

# 2. No remaining next/link imports (should use @/i18n/navigation)
rg "from 'next/link'" src --type ts

# 3. No hardcoded Korean strings (if full migration)
rg '[가-힣]' src --type ts -l

# 4. All message keys have English equivalents
node -e "
const ko = require('./messages/ko.json');
const en = require('./messages/en.json');
function checkKeys(a, b, prefix = '') {
  for (const k of Object.keys(a)) {
    const path = prefix ? prefix + '.' + k : k;
    if (typeof a[k] === 'object') checkKeys(a[k], b[k] || {}, path);
    else if (!b[k]) console.log('MISSING in en:', path);
  }
}
checkKeys(ko, en);
console.log('Key check complete');
"

# 5. Type check passes
npm run type-check
```
