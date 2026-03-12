# /saas-testing — Overview

This document covers the testing landscape for a Next.js 16 App Router SaaS project with Prisma 6, Supabase Auth, Polar payments, and Upstash Redis. It provides a decision flowchart, a project state scan procedure, and a summary of what each test layer covers.

---

## Testing Layers

### Unit Tests
Test isolated functions with all external dependencies mocked.

**What to test:**
- Server Action logic (after mocking `requireAuth`, `checkRateLimit`, Prisma)
- Utility functions (`src/lib/utils.ts`, plan helpers in `src/lib/payment/plans.ts`)
- Rate limiter abstraction logic (`src/lib/rate-limit.ts`)
- Zod schema validation (input validation branches)
- React component rendering with static props (shadcn/ui wrappers)

**Tools:** Vitest 3.x (recommended) or Jest 29.x

---

### Integration Tests
Test multiple layers together with a real or in-memory database, but mock external HTTP services.

**What to test:**
- Server Actions against a test Prisma database (Postgres or SQLite via `prisma-db-push`)
- Supabase Auth flow (mocked via MSW 2.x or `vi.mock`)
- Webhook handler (`/api/webhooks/polar`) processing mock Polar event payloads
- Middleware route protection logic (mock request/response objects)
- Rate limiter with in-memory fallback (`InMemoryRateLimiter`)

**Tools:** Vitest + MSW 2.x (recommended); Jest + nock as alternative

---

### E2E Tests
Test full user flows in a real browser against a running dev or staging environment.

**What to test:**
- Sign-up → email confirm → dashboard redirect
- Sign-in with email/password and with Google OAuth (mocked identity provider in local Supabase)
- Checkout flow: plan selection → Polar checkout → subscription active in dashboard
- Settings update → profile saved → page reflects changes
- Sign-out clears session and redirects to sign-in

**Tools:** Playwright 1.50+ (recommended) or Cypress 13.x

---

## Decision Flowchart

```
What do you need to test?
│
├── Isolated logic (functions, components, validation)
│   └── Unit tests with Vitest
│
├── Server Actions + database interactions
│   └── Integration tests with Vitest + MSW + test database
│
├── Full user flows in a browser
│   ├── Parallel execution, multiple browsers, CI-first → Playwright
│   └── Component-level, interactive debugging, Chrome-only → Cypress
│
└── API contract / webhook payload correctness
    └── Integration tests with MSW request handlers

Which unit/integration runner?
│
├── ESM-heavy codebase, fast HMR, Vite already in stack → Vitest
├── Large existing Jest suite, need Jest-compat migrations → Jest
└── CRA legacy project migrating to Next.js → Vitest (cleaner break)

Which E2E runner?
│
├── Need multi-browser (Chrome + Firefox + Safari/WebKit) → Playwright
├── Need component testing alongside E2E in same tool → Cypress
├── Already on Vercel + want Vercel Deployment Previews → Playwright (native support)
└── Team prefers GUI-first debugging experience → Cypress
```

---

## Recommended Defaults for This Stack

| Layer | Recommended | Alternative |
|-------|-------------|-------------|
| Unit + integration | Vitest 3.x | Jest 29.x |
| Component testing | @testing-library/react 16.x | React Testing Library + Jest |
| API mocking | MSW 2.x | nock, jest-fetch-mock |
| E2E | Playwright 1.50+ | Cypress 13.x |
| Assertions | Vitest built-in (`expect`) | @testing-library/jest-dom |
| Coverage | @vitest/coverage-v8 | c8, istanbul |

---

## Project State Scan

Before setting up tests, run this checklist to understand the current state:

```bash
# 1. Detect existing test configuration
ls vitest.config.* jest.config.* playwright.config.* cypress.config.* 2>/dev/null

# 2. Detect existing test packages
cat package.json | grep -E '"vitest|jest|playwright|cypress|msw|testing-library'

# 3. Check Node.js version (need 18+ for Vitest 3, Playwright 1.50)
node -v

# 4. Check for existing __tests__ directories or *.test.ts files
find src -name "*.test.*" -o -name "*.spec.*" 2>/dev/null | head -20

# 5. Confirm tsconfig paths alias (@/)
cat tsconfig.json | grep '"@/*"'

# 6. Confirm local Supabase is running (required for E2E)
npx supabase status 2>/dev/null || echo "Supabase not started"

# 7. Check for existing .env.test or .env.local
ls .env* 2>/dev/null
```

### What to look for

| Finding | Action |
|---------|--------|
| `vitest.config.ts` already exists | Ask user: extend or replace? |
| `jest` in `package.json` | Offer migration path (see `migration.md`) |
| Node < 18 | Upgrade Node before proceeding |
| No `@/*` path alias in tsconfig | Add `paths` configuration to vitest.config.ts |
| No `.env.test` | Create one from `.env.sample` with test values |

---

## File Layout After Setup

```
├── vitest.config.ts              # Unit + integration test runner config
├── playwright.config.ts          # E2E test runner config
├── src/
│   └── test/
│       ├── setup.ts              # Global test setup (vi.mock, jest-dom matchers)
│       ├── helpers/
│       │   ├── auth.ts           # Mock auth helpers (mockUser, mockSession)
│       │   ├── prisma.ts         # Test Prisma client + DB helpers
│       │   └── mocks/
│       │       ├── handlers.ts   # MSW request handlers
│       │       └── server.ts     # MSW Node server setup
│       └── factories/
│           ├── user.ts           # Test data factories (createUser, createProfile)
│           └── subscription.ts   # Test data factories (createSubscription)
├── src/
│   ├── actions/
│   │   └── __tests__/
│   │       ├── auth.test.ts
│   │       ├── subscription.test.ts
│   │       └── settings.test.ts
│   └── lib/
│       └── __tests__/
│           ├── rate-limit.test.ts
│           └── plans.test.ts
└── e2e/
    ├── auth.spec.ts              # Sign-up, sign-in, sign-out flows
    ├── billing.spec.ts           # Checkout + subscription management
    └── settings.spec.ts          # Profile update flows
```

---

## Environment Variables for Tests

Create `.env.test` (never commit real keys):

```bash
# Unit/integration: use local Supabase or mocks
DATABASE_URL="postgresql://postgres:postgres@127.0.0.1:54322/postgres"
DIRECT_URL="postgresql://postgres:postgres@127.0.0.1:54322/postgres"
NEXT_PUBLIC_SUPABASE_URL="http://127.0.0.1:54321"
NEXT_PUBLIC_SUPABASE_ANON_KEY="<local-anon-key-from-supabase-status>"
SUPABASE_SERVICE_ROLE_KEY="<local-service-role-key-from-supabase-status>"

# Mock payment gateway — no real Polar keys needed in tests
PAYMENT_GATEWAY="mock"

# Disable Upstash Redis in tests (falls back to InMemoryRateLimiter)
# Leave UPSTASH_REDIS_REST_URL and UPSTASH_REDIS_REST_TOKEN unset
```

---

## Quick Reference: Key Patterns in This Codebase

| Pattern | File | How to test |
|---------|------|-------------|
| Server Action auth check | `src/actions/auth.ts` | Mock `requireAuth()` with `vi.mock('@/lib/supabase/server')` |
| Rate limiting | `src/lib/rate-limit.ts` | Leave Upstash env vars unset → InMemoryRateLimiter activates |
| Prisma operations | `src/lib/prisma.ts` | Use test DB or mock `prisma.$transaction` |
| Payment gateway | `src/lib/payment/gateway.ts` | Set `PAYMENT_GATEWAY=mock` |
| Webhook verification | `src/app/api/webhooks/polar/route.ts` | Pass pre-built Polar event JSON with mock signature |

See `examples.md` for full code samples implementing each of these patterns.
