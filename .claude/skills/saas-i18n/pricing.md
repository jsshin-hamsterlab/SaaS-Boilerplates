# i18n Pricing

All runtime libraries covered in this skill are open-source and free to use. The real spend starts when you add a translation management platform (TMS), in-context editing, or machine-translation workflow automation.

---

## Libraries: All Free and Open-Source

| Library | License | Cost |
|---|---|---|
| next-intl | MIT | Free |
| @inlang/paraglide-js | MIT | Free |
| @lingui/react | MIT | Free |
| react-intl (FormatJS) | BSD-3-Clause | Free |
| next-international | MIT | Free |
| @tolgee/react | Apache 2.0 | Free (SDK only) |

---

## Translation Management Platforms (TMS)

When your translation workflow grows beyond JSON files in git, a TMS handles translator assignments, review workflows, glossaries, translation memory, and AI assistance.

---

## Tolgee

Tolgee remains the most product-team-friendly option because it combines runtime SDKs, in-context editing, AI translation, screenshots, and delivery features.

| Offering | Current public pricing signal | Notes |
|---|---|---|
| Self-hosted Free | `EUR 0` | Open-source, 10 seats |
| Self-hosted Business | `EUR 249/mo` | Includes 10,000 keys, 10 seats, AI customization, glossaries, tasks, Slack integration |
| Cloud Free | Free up to 500 keys for commercial projects | Tolgee docs still call out free use for small commercial projects |
| Open source | Business plan free for open-source projects | Strong option for OSS SaaS starters |

**Note (2026):** Tolgee is transitioning from a slot-based pricing model to a pay-as-you-go model based on translated string count. Current users keep existing pricing; new signups may see the new model. Machine translation credits are unified at €0.035 per 1,000 credits across all plans.

**Verdict:** Best fit when non-developers need in-context translation editing or when you want one platform to cover screenshots, editing, and delivery.

---

## Crowdin

Crowdin pricing is seat-free — all plans include unlimited translators. Pricing is based on hosted words and manager roles.

| Offering | Current public pricing signal | Notes |
|---|---|---|
| Free | `$0/mo` | 60,000 hosted words, 1 private project, 1 integration, Crowdin AI access |
| Pro | `$59/mo` | Broader word limits, more private projects, additional integrations |
| Team | `$179/mo` | Unlimited hosted words, more managers, branch workflows |
| Enterprise Team+ | `$450/mo` | Advanced security (SSO, SCIM, IP allowlists), SLA, high-volume automation |
| Open source | Free on approval | Unlimited OSS translation projects if approved |

**Verdict:** Great for teams that want Git-based automation, 700+ integrations, analytics, branch-aware workflows, and open-source sponsorship. 14-day free trial available.

---

## Phrase

Phrase moved to usage-based platform plans in 2025, with pricing depending on team size and features needed. Unlimited TMS seats across all paid plans.

| Plan | Current public pricing signal | Notes |
|---|---|---|
| Starter | From `~$135/mo` (billed annually) | Individuals and small teams — limited seat and volume capacity |
| Team | Mid-range tiers | Growing localization teams with more languages and workflow needs |
| Business | Enterprise-range | Complex workflows, advanced integrations, custom metadata |
| Enterprise | Custom | Large teams with custom SLAs, vendor management, and full platform access |
| Trial | 14-day free trial | Covers all plan features for evaluation |

**Verdict:** Powerful but expensive for a boilerplate. Phrase is best for enterprise teams that need complex multi-product workflow control from day one. Plans start at ~$135/mo annually; verify exact tiers at phrase.com/pricing as structure changes frequently.

---

## Lokalise

Lokalise rolled out a new pricing model in late 2025, replacing the older Explorer/Growth/Advanced tiers.

| Plan | Current public pricing signal | Notes |
|---|---|---|
| Free | `$0/mo` | 500 keys, 1 user, 1 project, 14-day trial of paid features |
| Start | `$120/mo` | First paid tier — suitable for small teams |
| Essential | `$230/mo` | More automation, integrations, and control |
| Pro | `$825/mo` | Full workflow automation, OTA delivery, advanced integrations |
| Enterprise | Custom | Security, SSO, support SLA, and bespoke capacity |

**Verdict:** Excellent when you want a polished TMS with strong automation, OTA delivery, and product-team workflows, but it is now priced for funded teams rather than hobby projects. Pricing verified November 2025.

---

## Weblate

Weblate remains the strongest pure open-source TMS if you want hosting flexibility and transparent string-based pricing.

| Offering | Current public pricing signal | Notes |
|---|---|---|
| Gratis | Free download | Self-manage; no support, no SLA |
| Hosted (entry) | From `EUR 19/mo` | All Weblate features; exact tiers depend on hosted string count |
| Hosted 10k | `EUR 47/mo` | ~10,000 hosted strings, 14-day trial |
| Hosted 40k | `EUR 70/mo` | Same features, more strings |
| Hosted 160k | `EUR 114/mo` | Good mid-market tier |
| Self-hosted Basic support | `EUR 53/mo` billed annually | Bring your own infrastructure |
| Self-hosted Extended support | `EUR 106/mo` billed annually | Adds stronger support posture |

**Verdict:** Best fit for teams that want open-source control, Git-native workflows, and predictable hosted pricing without locking into a more productized SaaS suite. All prices exclude VAT; EU end users incur additional 21% VAT.

---

## AI Translation Without a TMS

For small to medium SaaS projects, AI translation via Claude or GPT-4 is often sufficient without any paid TMS:

```bash
# Translate ko.json to English using Claude API
# Cost: ~$0.001-0.01 per full file translation (varies by file size)

cat messages/ko.json | \
  claude "Translate all values from Korean to English. Preserve JSON structure exactly. Preserve ICU placeholders like {name}, {count}. Return only valid JSON."  \
  > messages/en.json
```

**Approximate AI translation costs (2026 rates):**
- 100 keys (~500 words): typically pennies
- 1,000 keys (~5,000 words): usually well under $1
- Full re-translation of a small SaaS app: still cheaper than even the lowest paid TMS tier

**Workflow:**
1. Write/update Korean source strings
2. Run AI translation for modified files
3. Human review of critical strings (auth errors, legal text)
4. Commit translated files to git

This approach requires zero TMS subscription and works well when the development team owns translations.

---

## Recommendation for This Boilerplate

| Stage | Recommendation | Cost |
|---|---|---|
| MVP / early-stage | AI translation (Claude/GPT) + manual review | ~$0/month |
| Growing (1-3 languages) | AI translation + Tolgee self-hosted or Weblate | $0–€53/month |
| Scaling (3+ languages, non-dev translators) | Crowdin Pro/Team, Tolgee Business, or Lokalise Start | $59–$249/month |
| Enterprise | Phrase Business/Enterprise, Lokalise Pro, Crowdin Enterprise+ | $450+/month or custom |

For the typical SaaS boilerplate use case (Korean + English, developer team), AI translation with no TMS subscription is the right starting point.
