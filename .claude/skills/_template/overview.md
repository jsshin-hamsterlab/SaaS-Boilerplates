# [Skill Name] — Overview

<!-- Target length: 150-250 lines -->
<!-- This file is read during step 1 of the SKILL.md workflow. -->
<!-- Purpose: decision tree, architecture overview, tradeoffs, and recommended defaults. -->

## What This Skill Adds

TODO: 2-3 sentences describing the capability this skill adds to the boilerplate.
What problem does it solve? What does the user have after applying it?

## Decision Tree

TODO: Replace this with a decision tree that helps the user pick the right option.

```
Start here: What is your primary requirement?
│
├── [Criterion A]
│   ├── [Sub-criterion A1] → Recommended: [Option X]
│   └── [Sub-criterion A2] → Recommended: [Option Y]
│
├── [Criterion B]
│   └── [Any sub-criterion] → Recommended: [Option Z]
│
└── [Default / unsure]
    └── → Recommended: [Default Option] (best balance of DX and cost)
```

## Architecture Overview

TODO: Describe how this capability fits into the boilerplate architecture.
Include:
- Where the new code lives in the project structure
- Which existing files it modifies (middleware, schema, env, layout, etc.)
- Data flow diagram (ASCII is fine)

```
[User Action]
    │
    ▼
[Component / Route]
    │
    ▼
[Server Action / API Route]  ← src/actions/[name].ts
    │
    ▼
[Service Integration]        ← src/lib/[name]/
    │
    ▼
[Database / External API]
```

## Options at a Glance

TODO: Table of 4-6 options with key differentiators. Full comparison is in comparison.md.

| Option | Best For | Not Ideal When |
|--------|----------|----------------|
| TODO Option A | TODO use case | TODO constraint |
| TODO Option B | TODO use case | TODO constraint |
| TODO Option C | TODO use case | TODO constraint |
| TODO Option D | TODO use case | TODO constraint |

See `comparison.md` for detailed feature-by-feature analysis with current 2025-2026 pricing.

## Recommended Default

TODO: Name the default recommendation and justify it in 2-3 sentences.
What makes it the best starting point for most users of this boilerplate?

**Stack fit**: Explain why this option pairs well with Next.js 16 + Prisma 6 + Supabase.

## Files This Skill Modifies

TODO: List every file or directory that may be created or modified.

| File / Directory | Change |
|-----------------|--------|
| `prisma/schema.prisma` | TODO: describe schema additions |
| `src/lib/[name]/` | TODO: describe new lib files |
| `src/actions/[name].ts` | TODO: describe new Server Actions |
| `src/app/api/[name]/` | TODO: describe new API routes |
| `.env.sample` | TODO: describe new env vars added |

## Environment Variables

TODO: List all environment variables this skill introduces.

```bash
# Required
TODO_SERVICE_API_KEY=          # TODO: where to find this
TODO_SERVICE_WEBHOOK_SECRET=   # TODO: where to find this

# Optional
TODO_SERVICE_ENV=production    # sandbox | production (default: sandbox)
```

## Dependency Notes

TODO: Describe hard and soft dependencies.

- **Hard dependencies**: TODO (e.g., "Requires `saas-infra` because Prisma and Supabase must be configured first.")
- **Soft dependencies**: TODO (e.g., "Works better with `saas-billing` because subscription state is used for access control.")
- **Independent of**: TODO (list skills that are truly orthogonal)

## Known Limitations

TODO: List known limitations, edge cases, or gotchas that users should be aware of before applying this skill.

1. TODO: Limitation 1
2. TODO: Limitation 2
3. TODO: Limitation 3

## Further Reading

- `comparison.md` — Detailed provider/option comparison with pricing
- `examples.md` — Code examples for Next.js 16 + Prisma 6 + Supabase
- `setup-guide.md` — Step-by-step setup instructions
- `migration.md` — Migration from existing implementations
- `pricing.md` — Cost modeling and pricing breakdown
- `faq.md` — Common questions and edge cases
