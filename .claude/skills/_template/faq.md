# [Skill Name] — FAQ

<!-- Target length: 80-150 lines -->
<!-- This file is read during step 8 of the SKILL.md workflow. -->
<!-- Purpose: common questions, edge cases, and known gotchas. -->

## General

### Q: TODO: Common general question 1?

**A**: TODO: Answer. Be specific. Reference file paths when relevant (`src/lib/[name]/`, `.env.local`).

---

### Q: TODO: Common general question 2?

**A**: TODO: Answer.

---

### Q: Does this skill work without the saas-infra skill applied?

**A**: TODO: Describe whether this skill has a hard dependency on saas-infra or can be applied independently.
If it can work independently, describe any limitations.

---

## Configuration

### Q: TODO: Common configuration question 1?

**A**: TODO: Answer.

---

### Q: TODO: Common configuration question 2?

**A**: TODO: Answer with a code snippet if helpful.

```typescript
// TODO: example code
```

---

### Q: How do I switch providers after initial setup?

**A**: Read `migration.md` for a step-by-step guide. The high-level steps are:
1. Install new provider package
2. Update environment variables
3. Replace library files in `src/lib/[name]/`
4. Update Server Actions in `src/actions/[name].ts`
5. Remove old provider package
6. Run `npm run type-check`

---

## Development

### Q: How do I test this feature in local development?

**A**: TODO: Describe local dev testing approach.
- Does it require a live service, or is there a mock/sandbox mode?
- What environment variables are needed for local testing?

---

### Q: TODO: Common development question?

**A**: TODO: Answer.

---

## Production

### Q: TODO: Common production question 1?

**A**: TODO: Answer.

---

### Q: TODO: Common production question 2?

**A**: TODO: Answer.

---

### Q: What happens if the service is down or unreachable?

**A**: TODO: Describe the failure behavior.
- Does the app crash, or does it degrade gracefully?
- Is there a fallback or retry mechanism?
- What should users do to handle outages?

---

## Errors & Troubleshooting

### Q: I'm seeing `TODO: common error message`. What does it mean?

**A**: TODO: Explain the cause and fix.

Common causes:
1. TODO: Cause 1 — Fix: TODO
2. TODO: Cause 2 — Fix: TODO

---

### Q: Type errors after applying this skill. How do I fix them?

**A**: Run `npm run type-check` and address each error. Common causes after applying this skill:
- TODO: Common type error 1 and fix
- TODO: Common type error 2 and fix
- Missing `@types/[package]` — run `npm install -D @types/[package]`

---

### Q: TODO: Another common error question?

**A**: TODO: Answer.

---

## Cost & Billing

### Q: TODO: Common cost question?

**A**: TODO: Answer. Reference `pricing.md` for detailed cost modeling.

---

### Q: Will this skill's changes affect my existing billing/subscription setup?

**A**: TODO: Describe any interaction with the billing system.
If this skill is unrelated to billing, state that clearly.

---

## Edge Cases

### Q: TODO: Edge case question 1?

**A**: TODO: Answer.

---

### Q: TODO: Edge case question 2?

**A**: TODO: Answer.

---

## See Also

- `overview.md` — Architecture overview and decision tree
- `comparison.md` — Full provider comparison with current pricing
- `setup-guide.md` — Step-by-step setup instructions
- `migration.md` — Switching providers or upgrading
- `pricing.md` — Detailed cost modeling
