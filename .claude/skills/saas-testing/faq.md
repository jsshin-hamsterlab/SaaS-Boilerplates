# FAQ

Common questions about testing Next.js 16 App Router with Vitest, Playwright, MSW, and this boilerplate's specific patterns.

---

## Q1: Why does `vi.mock('next/headers')` need to be at the top of every test file?

Vitest hoists `vi.mock()` calls to the top of the compiled file (before imports) using a Babel/Vite transform — the same mechanism Jest uses. This means `vi.mock()` must be called in the module scope (not inside `describe` or `it` blocks) for hoisting to work correctly.

To avoid repeating this in every file, add the most common mocks to `src/test/setup.ts`:

```typescript
// src/test/setup.ts
vi.mock('next/headers', () => ({
  cookies: vi.fn(() => ({ getAll: vi.fn().mockReturnValue([]), set: vi.fn() })),
  headers: vi.fn(() => new Headers()),
}))
vi.mock('next/cache', () => ({
  revalidatePath: vi.fn(),
  revalidateTag: vi.fn(),
}))
vi.mock('next/navigation', () => ({
  redirect: vi.fn(),
  useRouter: vi.fn(() => ({ push: vi.fn(), replace: vi.fn() })),
  usePathname: vi.fn(() => '/'),
}))
```

---

## Q2: How do I test Server Actions that call `requireAuth()`?

`requireAuth()` calls Supabase's `getUser()` under the hood. Mock the Supabase server client:

```typescript
import { vi } from 'vitest'
import { mockUser } from '@/test/helpers/auth'

vi.mock('@/lib/supabase/server', () => ({
  createServerClient: vi.fn(() => ({
    auth: {
      getUser: vi.fn().mockResolvedValue({ data: { user: mockUser }, error: null }),
    },
  })),
}))
```

For unauthenticated tests, return `{ data: { user: null }, error: null }` — `requireAuth()` should throw, and your Server Action should propagate that error or catch and return `{ error: '...' }`.

---

## Q3: Prisma throws "Too many connections" when running tests in parallel. How do I fix it?

Two causes and fixes:

1. **Vitest thread pool**: Default thread pool creates many workers sharing Prisma connections. Switch to forks pool in `vitest.config.ts`:
   ```typescript
   test: {
     pool: 'forks',
   }
   ```

2. **Multiple test files hitting the same DB**: Use `--maxWorkers=2` in CI, or use a single shared Prisma client in your test helpers (not a new `PrismaClient()` per test file).

For integration tests that need database isolation, use `prisma.$transaction()` and roll back at the end:

```typescript
beforeEach(async () => {
  await prisma.$executeRaw`BEGIN`
})
afterEach(async () => {
  await prisma.$executeRaw`ROLLBACK`
})
```

---

## Q4: Can I test React Server Components with Testing Library?

Server Components are async functions that return JSX. You can call them directly in Vitest and `await` the result:

```typescript
import { render } from '@testing-library/react'
import DashboardPage from '@/app/(dashboard)/dashboard/page'

it('renders dashboard heading', async () => {
  // Mock auth and DB calls
  vi.mock('@/lib/supabase/server', ...)

  const jsx = await DashboardPage()  // RSC is just an async function
  const { getByRole } = render(jsx)
  expect(getByRole('heading')).toBeInTheDocument()
})
```

This works for simple RSCs. Complex RSCs that use `cache()`, `cookies()`, or nested async components require more comprehensive mocking.

---

## Q5: How do I test the Polar webhook handler without a real Polar signature?

Mock `validateEvent` from `@polar-sh/sdk/webhooks`:

```typescript
vi.mock('@polar-sh/sdk/webhooks', () => ({
  validateEvent: vi.fn().mockReturnValue({
    type: 'subscription.created',
    data: { id: 'sub-1', status: 'active', metadata: { userId: 'user-1' } },
  }),
}))
```

Then call the route handler directly without worrying about HMAC signature validation:

```typescript
const { POST } = await import('@/app/api/webhooks/polar/route')
const req = new NextRequest('http://localhost/api/webhooks/polar', {
  method: 'POST',
  body: JSON.stringify({ type: 'subscription.created' }),
})
const res = await POST(req)
expect(res.status).toBe(200)
```

---

## Q6: How do I run only unit tests in CI and skip E2E?

Add separate npm scripts and separate GitHub Actions jobs:

```json
{
  "scripts": {
    "test:unit": "vitest run",
    "test:e2e": "playwright test"
  }
}
```

In GitHub Actions, the `unit` job runs on every push; the `e2e` job runs only on `main` merges or nightly:

```yaml
e2e:
  if: github.ref == 'refs/heads/main' || github.event_name == 'schedule'
  ...
```

---

## Q7: The `InMemoryRateLimiter` is used in tests but I want to test the Upstash path. How?

Set `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` in your test environment to real local Redis or mock them with MSW:

```typescript
// In your MSW handlers
http.post('https://your-upstash-url.upstash.io/*', () => {
  return HttpResponse.json({ result: 1 })  // Redis SET/INCR returns 1
})
```

Or use a local Redis instance and set `UPSTASH_REDIS_REST_URL=http://localhost:8079` with the `@upstash/redis` HTTP adapter pointed at a local Redis proxy.

For most unit tests, leaving the Upstash env vars unset and testing with `InMemoryRateLimiter` is sufficient — the two implementations share the same `checkRateLimit()` interface.

---

## Q8: How do I mock Google OAuth in E2E tests?

Local Supabase (`supabase start`) includes a pre-configured Google OAuth mock at `http://127.0.0.1:54321/auth/v1/authorize`. It auto-approves the OAuth flow without a real Google account.

In Playwright, configure the base URL to use local Supabase and navigate normally:

```typescript
test('signs in with Google', async ({ page }) => {
  await page.goto('/sign-in')
  await page.getByRole('button', { name: /continue with google/i }).click()
  // Local Supabase OAuth mock redirects automatically
  await expect(page).toHaveURL('/dashboard', { timeout: 10000 })
})
```

No Playwright `page.route()` interception is needed when using local Supabase.

---

## Q9: Tests pass locally but fail in CI with "Cannot find module '@/lib/...'" errors.

This means the `@/` path alias is not resolving in the CI test environment. Check:

1. `vitest.config.ts` has the `vite-tsconfig-paths` plugin:
   ```typescript
   import tsconfigPaths from 'vite-tsconfig-paths'
   plugins: [react(), tsconfigPaths()]
   ```

2. `tsconfig.json` defines the alias:
   ```json
   { "compilerOptions": { "paths": { "@/*": ["./src/*"] } } }
   ```

3. `npm ci` (not `npm install`) is used in CI — `package-lock.json` must be committed and up to date.

---

## Q10: How do I test the `PAYMENT_GATEWAY=mock` path vs the real Polar path?

The `getPaymentGateway()` factory in `src/lib/payment/gateway.ts` reads `process.env.PAYMENT_GATEWAY`. Control this in tests by setting the env variable:

```typescript
// Use mock gateway (no Polar API calls)
process.env.PAYMENT_GATEWAY = 'mock'

// Or vi.stubEnv for isolated env control
vi.stubEnv('PAYMENT_GATEWAY', 'mock')
afterEach(() => vi.unstubAllEnvs())
```

For integration tests against real Polar API, set `PAYMENT_GATEWAY=polar` and `POLAR_ACCESS_TOKEN` with a Polar sandbox key. Polar provides a sandbox environment at sandbox.polar.sh.

---

## Q11: Do I need to run `supabase start` before running tests?

It depends on the test type:

| Test type | Supabase needed? |
|-----------|-----------------|
| Unit tests (all external mocked) | No |
| Integration tests (MSW mocking Supabase HTTP) | No |
| Integration tests (real Prisma + DB) | Yes (for DB connection) |
| E2E tests | Yes (for auth, real DB) |

For integration tests that only test Prisma operations (not Supabase Auth), you need a running PostgreSQL. Local Supabase provides this at `127.0.0.1:54322`. Alternatively, use a separate PostgreSQL instance or Neon serverless Postgres with a test branch.

---

## Q12: How do I check test coverage thresholds in CI to enforce quality gates?

Configure thresholds in `vitest.config.ts`:

```typescript
coverage: {
  thresholds: {
    lines: 70,
    functions: 70,
    branches: 65,
    statements: 70,
  },
}
```

Vitest exits with a non-zero status code if any threshold is not met, failing the CI job automatically. Start with conservative thresholds (60–70%) and raise them over time as the test suite matures.
