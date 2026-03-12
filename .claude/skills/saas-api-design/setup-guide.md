# Setup Guide

Step-by-step instructions for adding each API approach to the SaaS boilerplate. Follow only the section for your chosen approach.

---

## Prerequisites

All setups share these requirements:

1. The boilerplate is running locally (`npm run dev` works).
2. `npm run type-check` passes with zero errors.
3. You have created a feature branch:
   ```bash
   git checkout -b feat/api-design
   ```

---

## Option A: REST Route Handlers (No New Dependencies)

REST route handlers use only what is already installed. This is the fastest path to a working API.

### Step 1 — Create the v1 directory structure

```bash
mkdir -p src/app/api/v1/ping
mkdir -p src/app/api/v1/profiles
mkdir -p src/app/api/v1/subscriptions
```

### Step 2 — Add the ping endpoint

`src/app/api/v1/ping/route.ts`

```typescript
import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.json({ status: "ok", version: "1" });
}
```

### Step 3 — Add remaining endpoints

Follow the patterns in `examples.md` for `profiles` and `subscriptions`.

### Step 4 — Verify

```bash
npm run type-check
# then in a separate terminal:
npm run dev
curl http://localhost:3000/api/v1/ping
# Expected: {"status":"ok","version":"1"}

# Confirm existing routes are intact
curl http://localhost:3000/api/health
# Expected: {"status":"ok","timestamp":"..."}
```

---

## Option B: tRPC

### Step 1 — Install dependencies

```bash
npm install @trpc/server@^11 @trpc/client@^11 @trpc/react-query@^11 @tanstack/react-query@^5 superjson
```

### Step 2 — Create the server directory

```bash
mkdir -p src/server/routers
```

### Step 3 — Create tRPC init file

Create `src/server/trpc.ts` using the code in `examples.md` section 2.

### Step 4 — Create routers

Create `src/server/routers/profiles.ts` and `src/server/routers/index.ts` using the code in `examples.md` section 2.

### Step 5 — Create the HTTP route handler

```bash
mkdir -p src/app/api/trpc/\[trpc\]
```

Create `src/app/api/trpc/[trpc]/route.ts` using the code in `examples.md` section 2.

### Step 6 — Create tRPC client for use in Client Components

`src/lib/trpc/client.ts`

```typescript
import { createTRPCReact } from "@trpc/react-query";
import type { AppRouter } from "@/server/routers";

export const trpc = createTRPCReact<AppRouter>();
```

`src/lib/trpc/server.ts`

```typescript
import { createTRPCProxyClient, httpBatchLink } from "@trpc/client";
import superjson from "superjson";
import type { AppRouter } from "@/server/routers";

export const api = createTRPCProxyClient<AppRouter>({
  links: [
    httpBatchLink({
      url: `${process.env.NEXT_PUBLIC_APP_URL}/api/trpc`,
      transformer: superjson,
    }),
  ],
});
```

### Step 7 — Add TanStack Query provider

`src/components/providers.tsx` — wrap existing children with `QueryClientProvider`:

```typescript
"use client";

import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { trpc } from "@/lib/trpc/client";
import { httpBatchLink } from "@trpc/client";
import superjson from "superjson";
import { useState } from "react";

export function TRPCProvider({ children }: { children: React.ReactNode }) {
  const [queryClient] = useState(() => new QueryClient());
  const [trpcClient] = useState(() =>
    trpc.createClient({
      links: [
        httpBatchLink({
          url: "/api/trpc",
          transformer: superjson,
        }),
      ],
    })
  );

  return (
    <trpc.Provider client={trpcClient} queryClient={queryClient}>
      <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
    </trpc.Provider>
  );
}
```

### Step 8 — Verify

```bash
npm run type-check
npm run dev
curl -X POST http://localhost:3000/api/trpc/profiles.get \
  -H "Content-Type: application/json" \
  -d '{"json":null}'
```

---

## Option C: GraphQL Yoga

### Step 1 — Install dependencies

```bash
npm install graphql-yoga graphql
```

### Step 2 — Update next.config.ts

Open `next.config.ts` and add `"graphql"` to `serverExternalPackages`:

```typescript
const nextConfig: NextConfig = {
  serverExternalPackages: ["@polar-sh/sdk", "graphql"],
  // ... existing config
};
```

### Step 3 — Create the GraphQL route handler

```bash
mkdir -p src/app/api/graphql
```

Create `src/app/api/graphql/route.ts` using the code in `examples.md` section 3.

### Step 4 — (Optional) Add GraphiQL in development

GraphQL Yoga includes GraphiQL out of the box. Visit `http://localhost:3000/api/graphql` in your browser during development to access the interactive playground.

To disable GraphiQL in production:

```typescript
const yoga = createYoga({
  schema,
  graphqlEndpoint: "/api/graphql",
  graphiql: process.env.NODE_ENV !== "production",
});
```

### Step 5 — Verify

```bash
npm run type-check
npm run dev
curl -X POST http://localhost:3000/api/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ me { userId name } }"}'
```

---

## Option D: Apollo Server

### Step 1 — Install dependencies

```bash
npm install @apollo/server graphql
```

### Step 2 — Update next.config.ts

```typescript
const nextConfig: NextConfig = {
  serverExternalPackages: ["@polar-sh/sdk", "graphql", "@apollo/server"],
};
```

### Step 3 — Create the Apollo handler

```bash
mkdir -p src/app/api/graphql
```

`src/app/api/graphql/route.ts`

```typescript
import { ApolloServer } from "@apollo/server";
import { startServerAndCreateNextHandler } from "@as-integrations/next";
import { prisma } from "@/lib/prisma";
import { requireAuth } from "@/lib/supabase/server";

// Install adapter: npm install @as-integrations/next
const server = new ApolloServer({
  typeDefs: `
    type Profile { userId: String! name: String createdAt: String! }
    type Query { me: Profile }
  `,
  resolvers: {
    Query: {
      me: async () => {
        const user = await requireAuth();
        return prisma.profile.findUnique({ where: { userId: user.id } });
      },
    },
  },
});

const handler = startServerAndCreateNextHandler(server, {
  context: async () => ({ prisma }),
});

export { handler as GET, handler as POST };
```

Note: Apollo Server 4 requires `export const runtime = "nodejs"` because it uses Node.js APIs not available in the Edge Runtime:

```typescript
export const runtime = "nodejs";
```

### Step 4 — Verify

```bash
npm install @as-integrations/next
npm run type-check
npm run dev
curl -X POST http://localhost:3000/api/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ me { userId } }"}'
```

---

## Option E: OpenAPI Generation

### Step 1 — Install dependencies

```bash
npm install @asteasolutions/zod-to-openapi
```

### Step 2 — Create the OpenAPI registry

Create `src/lib/openapi.ts` using the code in `examples.md` section 8.

### Step 3 — Create the spec endpoint

```bash
mkdir -p "src/app/api/v1/openapi.json"
```

Create `src/app/api/v1/openapi.json/route.ts` using the code in `examples.md` section 8.

### Step 4 — (Optional) Add Swagger UI

```bash
npm install swagger-ui-react
npm install --save-dev @types/swagger-ui-react
```

`src/app/api/v1/docs/page.tsx`

```typescript
"use client";

import SwaggerUI from "swagger-ui-react";
import "swagger-ui-react/swagger-ui.css";

export default function ApiDocsPage() {
  return <SwaggerUI url="/api/v1/openapi.json" />;
}
```

### Step 5 — Verify

```bash
npm run type-check
npm run dev
curl -s http://localhost:3000/api/v1/openapi.json | jq .info
# Expected: {"title":"SaaS API","version":"1.0.0"}
```

---

## Post-Setup Checklist

After completing any setup:

- [ ] `npm run type-check` passes with zero errors
- [ ] New endpoint returns expected response
- [ ] `GET /api/health` still returns `{"status":"ok","timestamp":"..."}`
- [ ] `POST /api/webhooks/polar` route file is unchanged
- [ ] Rate limiting is applied in every new route handler
- [ ] Auth is enforced on all protected endpoints
- [ ] No `console.log` debug statements left in route files
