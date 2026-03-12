# API Design Examples

All examples use the patterns established in this boilerplate: `@/` imports, `requireAuth()`, `checkRateLimit()`, zod validation, and `{ error: string }` / `{ success: true }` response shapes.

---

## 1. REST Route Handler Patterns with Zod Validation

### Ping / Health Check for v1

`src/app/api/v1/ping/route.ts`

```typescript
import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.json({ status: "ok", version: "1" });
}
```

### Typed Collection Endpoint (GET + POST)

`src/app/api/v1/profiles/route.ts`

```typescript
import { NextRequest, NextResponse } from "next/server";
import { z } from "zod";
import { prisma } from "@/lib/prisma";
import { requireAuth } from "@/lib/supabase/server";
import { checkRateLimit } from "@/lib/rate-limit";

const UpdateProfileSchema = z.object({
  name: z.string().min(1).max(100),
  bio: z.string().max(500).optional(),
});

// GET /api/v1/profiles — returns current user's profile
export async function GET() {
  const user = await requireAuth();

  const { success } = await checkRateLimit(user.id, "api");
  if (!success) {
    return NextResponse.json({ error: "Rate limit exceeded" }, { status: 429 });
  }

  const profile = await prisma.profile.findUnique({
    where: { userId: user.id },
  });

  if (!profile) {
    return NextResponse.json({ error: "Profile not found" }, { status: 404 });
  }

  return NextResponse.json({ data: profile });
}

// PATCH /api/v1/profiles — updates current user's profile
export async function PATCH(request: NextRequest) {
  const user = await requireAuth();

  const { success } = await checkRateLimit(user.id, "api");
  if (!success) {
    return NextResponse.json({ error: "Rate limit exceeded" }, { status: 429 });
  }

  let body: unknown;
  try {
    body = await request.json();
  } catch {
    return NextResponse.json({ error: "Invalid JSON" }, { status: 400 });
  }

  const parsed = UpdateProfileSchema.safeParse(body);
  if (!parsed.success) {
    return NextResponse.json(
      { error: "Validation failed", details: parsed.error.flatten() },
      { status: 422 }
    );
  }

  const profile = await prisma.profile.update({
    where: { userId: user.id },
    data: parsed.data,
  });

  return NextResponse.json({ data: profile });
}
```

### Dynamic Route (GET /api/v1/users/[id])

`src/app/api/v1/users/[id]/route.ts`

```typescript
import { NextRequest, NextResponse } from "next/server";
import { prisma } from "@/lib/prisma";
import { requireAuth } from "@/lib/supabase/server";
import { checkRateLimit } from "@/lib/rate-limit";

// Next.js 16: params is async
export async function GET(
  _request: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const user = await requireAuth();
  const { id } = await params;

  const { success } = await checkRateLimit(user.id, "api");
  if (!success) {
    return NextResponse.json({ error: "Rate limit exceeded" }, { status: 429 });
  }

  const profile = await prisma.profile.findUnique({
    where: { userId: id },
    select: { userId: true, name: true, createdAt: true },
  });

  if (!profile) {
    return NextResponse.json({ error: "User not found" }, { status: 404 });
  }

  return NextResponse.json({ data: profile });
}
```

---

## 2. tRPC Router Setup with Prisma Context and Auth

### tRPC Initialization

`src/server/trpc.ts`

```typescript
import { initTRPC, TRPCError } from "@trpc/server";
import { cache } from "react";
import superjson from "superjson";
import { createClient } from "@/lib/supabase/server";
import { prisma } from "@/lib/prisma";
import { checkRateLimit } from "@/lib/rate-limit";

export const createTRPCContext = cache(async () => {
  const supabase = await createClient();
  const {
    data: { user },
  } = await supabase.auth.getUser();

  return { supabase, prisma, user };
});

type Context = Awaited<ReturnType<typeof createTRPCContext>>;

const t = initTRPC.context<Context>().create({
  transformer: superjson,
});

export const router = t.router;
export const publicProcedure = t.procedure;

// Middleware: require authenticated user
const enforceAuth = t.middleware(({ ctx, next }) => {
  if (!ctx.user) {
    throw new TRPCError({ code: "UNAUTHORIZED" });
  }
  return next({ ctx: { ...ctx, user: ctx.user } });
});

// Middleware: rate limit per user
const rateLimit = t.middleware(async ({ ctx, next }) => {
  if (ctx.user) {
    const { success } = await checkRateLimit(ctx.user.id, "api");
    if (!success) {
      throw new TRPCError({ code: "TOO_MANY_REQUESTS" });
    }
  }
  return next();
});

export const protectedProcedure = t.procedure
  .use(enforceAuth)
  .use(rateLimit);
```

### tRPC Router

`src/server/routers/profiles.ts`

```typescript
import { z } from "zod";
import { router, protectedProcedure } from "@/server/trpc";
import { TRPCError } from "@trpc/server";

export const profilesRouter = router({
  get: protectedProcedure.query(async ({ ctx }) => {
    const profile = await ctx.prisma.profile.findUnique({
      where: { userId: ctx.user.id },
    });
    if (!profile) throw new TRPCError({ code: "NOT_FOUND" });
    return profile;
  }),

  update: protectedProcedure
    .input(
      z.object({
        name: z.string().min(1).max(100),
        bio: z.string().max(500).optional(),
      })
    )
    .mutation(async ({ ctx, input }) => {
      return ctx.prisma.profile.update({
        where: { userId: ctx.user.id },
        data: input,
      });
    }),
});
```

`src/server/routers/index.ts`

```typescript
import { router } from "@/server/trpc";
import { profilesRouter } from "./profiles";

export const appRouter = router({
  profiles: profilesRouter,
});

export type AppRouter = typeof appRouter;
```

### tRPC Route Handler

`src/app/api/trpc/[trpc]/route.ts`

```typescript
import { fetchRequestHandler } from "@trpc/server/adapters/fetch";
import { appRouter } from "@/server/routers";
import { createTRPCContext } from "@/server/trpc";

const handler = (req: Request) =>
  fetchRequestHandler({
    endpoint: "/api/trpc",
    req,
    router: appRouter,
    createContext: createTRPCContext,
    onError({ error }) {
      if (error.code === "INTERNAL_SERVER_ERROR") {
        console.error("[tRPC] Internal error:", error);
      }
    },
  });

export { handler as GET, handler as POST };
```

---

## 3. GraphQL Schema with Prisma-Backed Resolvers (GraphQL Yoga)

`src/app/api/graphql/route.ts`

```typescript
import { createSchema, createYoga } from "graphql-yoga";
import { prisma } from "@/lib/prisma";
import { requireAuth } from "@/lib/supabase/server";
import { checkRateLimit } from "@/lib/rate-limit";

const schema = createSchema({
  typeDefs: /* GraphQL */ `
    type Profile {
      userId: String!
      name: String
      createdAt: String!
    }

    type Query {
      me: Profile
    }

    input UpdateProfileInput {
      name: String
    }

    type Mutation {
      updateProfile(input: UpdateProfileInput!): Profile
    }
  `,
  resolvers: {
    Query: {
      me: async () => {
        const user = await requireAuth();
        const { success } = await checkRateLimit(user.id, "api");
        if (!success) throw new Error("Rate limit exceeded");

        return prisma.profile.findUnique({ where: { userId: user.id } });
      },
    },
    Mutation: {
      updateProfile: async (_parent: unknown, { input }: { input: { name?: string } }) => {
        const user = await requireAuth();
        const { success } = await checkRateLimit(user.id, "api");
        if (!success) throw new Error("Rate limit exceeded");

        return prisma.profile.update({
          where: { userId: user.id },
          data: input,
        });
      },
    },
  },
});

const yoga = createYoga({ schema, graphqlEndpoint: "/api/graphql" });

export const { GET, POST } = yoga;
```

---

## 4. API Versioning Strategies

### Path-Based Versioning (Recommended)

All v1 routes live under `src/app/api/v1/`. When breaking changes are needed, create `src/app/api/v2/` with updated handlers.

```
GET /api/v1/profiles    ← stable
GET /api/v2/profiles    ← new shape, runs in parallel during migration
```

Deprecation header for old versions:

```typescript
// src/app/api/v1/profiles/route.ts — add deprecation notice
export async function GET() {
  const response = NextResponse.json({ data: profile });
  response.headers.set(
    "Deprecation",
    'version="v1"; sunset="2026-12-31"'
  );
  response.headers.set("Link", '</api/v2/profiles>; rel="successor-version"');
  return response;
}
```

### Header-Based Versioning (Alternative)

```typescript
// src/app/api/profiles/route.ts — single route, version from header
export async function GET(request: NextRequest) {
  const version = request.headers.get("api-version") ?? "1";

  if (version === "2") {
    return handleV2(request);
  }
  return handleV1(request);
}
```

Header-based versioning is harder to cache at CDN level and not recommended for new APIs in this boilerplate.

---

## 5. Rate Limiting Per API Endpoint

Extending the existing `checkRateLimit()` from `@/lib/rate-limit`:

```typescript
// Use a preset directly — presets: auth, default, api, subscription, webhook
const { success, remaining } = await checkRateLimit(user.id, "api");
// "api" preset = 30 requests/minute per identifier

// Return remaining count in headers (good API hygiene)
if (!success) {
  return NextResponse.json(
    { error: "Rate limit exceeded" },
    {
      status: 429,
      headers: {
        "Retry-After": "60",
        "X-RateLimit-Remaining": "0",
      },
    }
  );
}
```

For stricter limits on sensitive endpoints, pass the user IP as the identifier:

```typescript
import { headers } from "next/headers";

const headersList = await headers();
const ip = headersList.get("x-forwarded-for") ?? "anonymous";
const { success } = await checkRateLimit(ip, "auth");
// auth preset = 10 requests/minute — good for login, password reset
```

---

## 6. API Key Authentication for External Consumers

`src/lib/api-key.ts`

```typescript
import { prisma } from "@/lib/prisma";
import { createHash } from "crypto";

export function hashApiKey(key: string): string {
  return createHash("sha256").update(key).digest("hex");
}

export async function validateApiKey(
  rawKey: string
): Promise<{ userId: string } | null> {
  const hash = hashApiKey(rawKey);

  const apiKey = await prisma.apiKey.findUnique({
    where: { keyHash: hash },
    select: { userId: true, expiresAt: true, revokedAt: true },
  });

  if (!apiKey) return null;
  if (apiKey.revokedAt) return null;
  if (apiKey.expiresAt && apiKey.expiresAt < new Date()) return null;

  return { userId: apiKey.userId };
}
```

Usage in a route handler:

```typescript
import { NextRequest, NextResponse } from "next/server";
import { validateApiKey } from "@/lib/api-key";
import { checkRateLimit } from "@/lib/rate-limit";

export async function GET(request: NextRequest) {
  const authHeader = request.headers.get("authorization");
  if (!authHeader?.startsWith("Bearer ")) {
    return NextResponse.json({ error: "Missing API key" }, { status: 401 });
  }

  const rawKey = authHeader.slice(7);
  const principal = await validateApiKey(rawKey);
  if (!principal) {
    return NextResponse.json({ error: "Invalid or expired API key" }, { status: 401 });
  }

  const { success } = await checkRateLimit(principal.userId, "api");
  if (!success) {
    return NextResponse.json({ error: "Rate limit exceeded" }, { status: 429 });
  }

  // ... handler logic
}
```

Add the `ApiKey` model to `prisma/schema.prisma`:

```prisma
model ApiKey {
  id        String    @id @default(cuid())
  userId    String
  keyHash   String    @unique
  label     String?
  expiresAt DateTime?
  revokedAt DateTime?
  createdAt DateTime  @default(now())

  profile Profile @relation(fields: [userId], references: [userId], onDelete: Cascade)
}
```

---

## 7. Webhook Endpoint Design Patterns

Follow the existing `src/app/api/webhooks/polar/route.ts` pattern for new webhooks:

```typescript
// src/app/api/webhooks/[provider]/route.ts
import { NextResponse } from "next/server";
import { headers } from "next/headers";
import { checkRateLimit } from "@/lib/rate-limit";
import { createHmac, timingSafeEqual } from "crypto";

export async function POST(request: Request) {
  const headersList = await headers();
  const ip = headersList.get("x-forwarded-for") ?? "unknown";

  // 1. Rate limit by IP
  const { success } = await checkRateLimit(ip, "webhook");
  if (!success) {
    return NextResponse.json({ error: "Rate limited" }, { status: 429 });
  }

  // 2. Body size guard
  const contentLength = parseInt(headersList.get("content-length") ?? "0");
  if (contentLength > 65536) {
    return NextResponse.json({ error: "Payload too large" }, { status: 413 });
  }

  // 3. Read raw body for signature verification
  const rawBody = await request.text();

  // 4. Signature verification (HMAC-SHA256)
  const signature = headersList.get("x-webhook-signature") ?? "";
  const secret = process.env.WEBHOOK_SECRET ?? "";
  const expected = createHmac("sha256", secret).update(rawBody).digest("hex");
  const expectedBuf = Buffer.from(`sha256=${expected}`);
  const receivedBuf = Buffer.from(signature);

  if (
    expectedBuf.length !== receivedBuf.length ||
    !timingSafeEqual(expectedBuf, receivedBuf)
  ) {
    return NextResponse.json({ error: "Invalid signature" }, { status: 401 });
  }

  // 5. Parse and handle
  let body: unknown;
  try {
    body = JSON.parse(rawBody);
  } catch {
    return NextResponse.json({ error: "Invalid JSON" }, { status: 400 });
  }

  // ... event handling

  return NextResponse.json({ received: true });
}
```

---

## 8. OpenAPI Spec Generation from Route Handlers

`src/lib/openapi.ts`

```typescript
import {
  OpenAPIRegistry,
  OpenApiGeneratorV31,
  extendZodWithOpenApi,
} from "@asteasolutions/zod-to-openapi";
import { z } from "zod";

extendZodWithOpenApi(z);

const registry = new OpenAPIRegistry();

// Register schemas
export const ProfileSchema = registry.register(
  "Profile",
  z.object({
    userId: z.string().openapi({ example: "user_123" }),
    name: z.string().nullable().openapi({ example: "Jane Smith" }),
    createdAt: z.string().datetime(),
  })
);

// Register paths
registry.registerPath({
  method: "get",
  path: "/api/v1/profiles",
  description: "Get the current user profile",
  security: [{ bearerAuth: [] }],
  responses: {
    200: {
      description: "Profile retrieved",
      content: { "application/json": { schema: z.object({ data: ProfileSchema }) } },
    },
    401: {
      description: "Unauthorized",
      content: { "application/json": { schema: z.object({ error: z.string() }) } },
    },
  },
});

export function generateOpenApiSpec() {
  const generator = new OpenApiGeneratorV31(registry.definitions);
  return generator.generateDocument({
    openapi: "3.1.0",
    info: { title: "SaaS API", version: "1.0.0" },
    servers: [{ url: process.env.NEXT_PUBLIC_APP_URL ?? "http://localhost:3000" }],
  });
}
```

`src/app/api/v1/openapi.json/route.ts`

```typescript
import { NextResponse } from "next/server";
import { generateOpenApiSpec } from "@/lib/openapi";

export const dynamic = "force-static";

export function GET() {
  return NextResponse.json(generateOpenApiSpec());
}
```

---

## 9. Error Response Standardization

Create a shared error helper to ensure consistent shapes:

`src/lib/api-error.ts`

```typescript
import { NextResponse } from "next/server";

type ApiErrorCode =
  | "UNAUTHORIZED"
  | "FORBIDDEN"
  | "NOT_FOUND"
  | "VALIDATION_FAILED"
  | "RATE_LIMITED"
  | "INTERNAL_ERROR";

const STATUS_MAP: Record<ApiErrorCode, number> = {
  UNAUTHORIZED: 401,
  FORBIDDEN: 403,
  NOT_FOUND: 404,
  VALIDATION_FAILED: 422,
  RATE_LIMITED: 429,
  INTERNAL_ERROR: 500,
};

export function apiError(
  code: ApiErrorCode,
  message: string,
  details?: unknown
) {
  return NextResponse.json(
    { error: message, code, ...(details ? { details } : {}) },
    { status: STATUS_MAP[code] }
  );
}
```

Usage:

```typescript
import { apiError } from "@/lib/api-error";

// In a route handler
if (!profile) return apiError("NOT_FOUND", "Profile not found");
if (!success)  return apiError("RATE_LIMITED", "Too many requests");

// With zod details
const parsed = Schema.safeParse(body);
if (!parsed.success) {
  return apiError("VALIDATION_FAILED", "Invalid request body", parsed.error.flatten());
}
```
