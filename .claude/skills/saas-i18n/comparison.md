# i18n Library Comparison

Checked on March 12, 2026 against npm package metadata and official docs/pricing pages. Versions below are current npm releases; favor feature fit over weekly-download vanity metrics.

---

## Quick Reference Table

| Library | npm Package | Version | App Router | Routing model | Bundle impact | Type safety |
|---|---|---|---|---|---|---|
| **next-intl** | `next-intl` | 4.8.3 | First-class | Built-in `createMiddleware` / `proxy.ts` pattern | Medium | Good |
| **Paraglide.js** | `@inlang/paraglide-js` | 2.13.0 | Strong | Plugin-driven + generated runtime | Minimal | Excellent |
| **Lingui** | `@lingui/react` | 5.9.2 | Good | Bring your own routing | Small | Good |
| **react-intl** | `react-intl` | 8.1.3 | Usable, not specialized | Bring your own routing | Large | Moderate |
| **next-international** | `next-international` | 1.3.1 | Good | Lightweight locale helper | Small | Excellent |
| **Tolgee** | `@tolgee/react` | 6.3.0 | Good | Usually paired with next-intl for pathname routing | Medium+ | Moderate |

---

## 1. next-intl (Recommended for this boilerplate)

**Package:** `next-intl`
**Version:** 4.8.3
### Pros
- Next.js App Router + RSC is the primary use case — documentation is excellent
- `getTranslations()` works in async Server Components and Server Actions
- `useTranslations()` for Client Components with identical API
- Built-in locale routing middleware (`createMiddleware`) that maps cleanly to Next.js 16 `proxy.ts`
- `createNavigation()` produces locale-aware `Link`, `redirect`, `useRouter`, `usePathname` — drop-in replacements
- ICU MessageFormat: plurals, ordinals, select, date/time, number formatting
- Type augmentation: add `messages` to TypeScript for key autocompletion (optional but recommended)
- Active maintenance, frequent releases

### Cons
- Middleware must be chained with existing Supabase auth middleware — requires careful ordering
- All messages sent to client by default — large message files increase JS bundle
- Not compile-time type-safe (keys are validated at runtime unless you add TypeScript augmentation)
- Several config files required: `routing.ts`, `request.ts`, `navigation.ts`
- The `[locale]` segment restructuring requires moving all pages under a new folder

### Middleware Chaining Complexity: HIGH
The `createMiddleware(routing)` function returns a `NextResponse`. You must check whether it issued a redirect before running Supabase session refresh, otherwise auth logic may fire on redirect responses, causing loops.

### 2025/2026 Status
Version 4.8.3 remains the default recommendation for App Router projects. Key v4.0 changes: the locale cookie now defaults to a **session cookie** (GDPR-friendly — only set when a user explicitly switches to a non-default locale), `NextIntlClientProvider` inherits `messages` and `formats` automatically (no longer need to pass them as props), and `getRequestConfig` must now return `locale`. The ecosystem around `proxy.ts`, localized pathnames, and Server Components is now mature enough that most SaaS teams can adopt it without custom infrastructure.

---

## 2. Paraglide.js (by Inlang)

**Package:** `@inlang/paraglide-js`
**Version:** 2.13.0
### Pros
- **Compile-time type safety** — referencing a non-existent message key is a build error, not a runtime error
- **Tree-shaking** — only messages actually used in code are included in the bundle
- Per-page bundle splitting: each page only loads its own messages
- Next.js plugin (`@inlang/paraglide-next`) handles App Router routing
- Inlang ecosystem: Fink translation editor, Sherlock VS Code extension for key management
- Growing CLI tooling for message extraction and synchronization

### Cons
- Smaller community and fewer Stack Overflow answers than next-intl
- Uses Inlang's own message format (`.inlang/` project files) — not plain JSON by default
- Migrating existing JSON message files requires format conversion
- Less documentation on complex ICU patterns compared to next-intl
- The `@inlang/paraglide-next` routing layer is newer and less battle-tested

### Middleware Chaining Complexity: MEDIUM
Paraglide's Next.js plugin handles routing at the plugin level in `next.config.ts`, reducing direct middleware conflicts. However, you still need to ensure locale detection doesn't override Supabase session cookies.

### 2025/2026 Status
Version 2.14.0 is a serious option now, not just an experiment. Choose it when you want compile-time key guarantees, generated message helpers, and the smallest possible client payloads.

---

## 3. Lingui

**Package:** `@lingui/react`
**Version:** 5.9.2
### Pros
- Macro-based: `t\`Hello\``, `<Trans>Hello</Trans>`, `<Plural>` — ergonomic for developers
- Compilation step produces optimized runtime — smaller than runtime-only libraries
- `lingui extract` CLI scans source files and generates `.po`/`.json` message catalogs
- PO file format is widely supported by professional translation tools (Poedit, Transifex, Crowdin)
- React Server Components support via `@lingui/react/server`
- v5 added improved TypeScript support

### Cons
- **No built-in routing or middleware** — you must implement locale detection and URL routing yourself
- Babel or SWC plugin required for macros — adds build configuration complexity
- Next.js App Router-specific documentation is limited compared to next-intl
- Learning curve: macro syntax differs from standard React patterns
- v6 is in prerelease as of early 2026 — stable track is still v5
- Minimum Node.js 22.19+ required as of recent versions

### Middleware Chaining Complexity: LOW
Lingui has no middleware, so there is nothing to chain. You add locale detection logic to your existing middleware independently.

### 2025/2026 Status
Version 5.9.2 is still the stable choice. v5 added React 19 support and Vite 6 compatibility. The `@lingui/macro` package has been deprecated — use `@lingui/react/macro` directly. Lingui stays compelling for translator-heavy teams that already rely on PO workflows and want extraction-first ergonomics more than turnkey Next.js routing.

---

## 4. react-intl (FormatJS)

**Package:** `react-intl`
**Version:** 8.1.3
### Pros
- Largest adoption by raw numbers — many existing projects use it
- Complete ICU MessageFormat support
- Rich date/number/relative-time formatter built-in
- Extensive tooling (`babel-plugin-formatjs` for message extraction)
- `@formatjs/intl` for non-React environments (Node.js, Worker)

### Cons
- **No Next.js App Router-specific routing, middleware, or locale segment support**
- `IntlProvider` must be placed at client boundaries — conflicts with RSC architecture
- You must design locale URL segments, routing, and middleware entirely yourself
- Bundle size is larger than newer alternatives
- New App Router projects have better options — react-intl shines in existing projects

### Middleware Chaining Complexity: LOW (but routing is manual)
No middleware provided. Any locale routing you build is independent of react-intl.

### 2025/2026 Status
Version 8.1.3 is stable and maintained, but it remains a legacy-first option for App Router work. Reach for it when you are preserving an existing FormatJS investment, not when starting fresh.

---

## 5. next-international

**Package:** `next-international`
**Version:** 1.3.1
### Pros
- 100% TypeScript type safety — messages defined as TypeScript objects
- Autocompletion for every translation key — key typos are impossible
- Clean API: separate `createI18n()` for server, `createI18nClient()` for client
- App Router-specific design from the beginning
- Lightweight bundle

### Cons
- Very small community and ecosystem
- TS/JSON dictionary approach — no ICU MessageFormat plurals or date formatting built-in
- Translation platform tooling is minimal
- Less suitable for large projects with many languages or complex formatting needs
- Relatively low maintenance activity

### Middleware Chaining Complexity: MEDIUM
Provides a middleware helper for locale detection and cookie setting, which needs to be chained with Supabase auth middleware.

### 2025/2026 Status
Version 1.3.1 remains a niche but usable choice for developer-owned projects. It is strongest when you want typed dictionaries and minimal ceremony, and weakest when you need enterprise translation workflows.

---

## 6. Tolgee

**Package:** `@tolgee/react`
**Version:** 6.3.0

### Pros
- **In-context translation** — users (or translators) can click text on the live page to edit it directly
- Full translation management platform: web UI, AI translation (GPT-based), translation memory, screenshots
- Self-hostable (open-source server) or Tolgee Cloud
- `@tolgee/next` package with App Router support
- Supports multiple file formats: JSON, XLIFF, PO, CSV

### Cons
- Architecture is platform-first — you depend on the Tolgee server for full functionality
- Bundle size increases with the in-context editing SDK
- URL-based locale routing requires combining with a routing library (usually next-intl)
- More complex architecture than a pure library
- Paid cloud hosting for production workloads (see pricing.md)

### Middleware Chaining Complexity: MEDIUM (when combined with next-intl for routing)
Tolgee itself doesn't add middleware, but the recommended pattern combines Tolgee (translation management) with next-intl (routing), meaning both middleware considerations apply.

### 2025/2026 Status
Version 6.3.0 is best thought of as a translation platform, not a pure i18n runtime. Tolgee is transitioning to a strings-based pay-as-you-go pricing model (replacing the older slot-based model). It shines when product managers, support, or localization vendors need in-context editing, screenshots, AI-assisted translation, and delivery automation.

---

## Middleware Chaining Summary

| Library | Provides Middleware? | Chaining Risk with Supabase Auth |
|---|---|---|
| next-intl | Yes (`createMiddleware`) | HIGH — must handle redirect detection and Next.js 16 `proxy.ts` placement |
| Paraglide | Via Next.js plugin (config-level) | MEDIUM — plugin level, less direct conflict |
| Lingui | No | NONE — locale logic is separate |
| react-intl | No | NONE — locale logic is separate |
| next-international | Yes (locale detection helper) | MEDIUM — straightforward chaining |
| Tolgee | No | NONE (when used standalone) |

---

## Also Worth Watching

| Library | Why it matters | Why it is not the default here |
|---|---|---|
| `typesafe-i18n` | Strong compile-time guarantees, lightweight runtime | More manual App Router integration than Paraglide or next-intl |
| `i18next` / `react-i18next` | Massive ecosystem, many plugins and TMS integrations | Flexible but overkill for most greenfield Next.js 16 SaaS apps |

---

## Bundle Size Comparison (approximate)

| Library | Client JS Added | Notes |
|---|---|---|
| next-intl | +20-40 KB (gzipped) | Depends on message file size sent to client |
| Paraglide | +2-5 KB + only used messages | Tree-shaken per component |
| Lingui | +10-15 KB | Compiled messages, not full ICU runtime |
| react-intl | +35-50 KB | Full ICU runtime included |
| next-international | +5-10 KB | Minimal runtime |
| Tolgee | +30-60 KB | Includes in-context editing SDK |

---

## Recommendation Matrix

| Use Case | Recommended |
|---|---|
| New App Router project, standard needs | **next-intl** |
| Bundle size is critical (mobile-first SaaS) | **Paraglide.js** |
| Professional translators using PO files | **Lingui** |
| Maintaining existing codebase | **react-intl** (stay) or **next-intl** (migrate) |
| Non-developer translation team | **Tolgee** + next-intl for routing |
| Small project, developer-only translations | **next-international** |
| Need in-context editing plus product-team workflows | **Tolgee** + next-intl |
