
# /notification

## Overview

This skill adds a notification layer to this Next.js SaaS boilerplate. It covers three notification types:

- **In-app notifications** — a bell icon with a notification feed inside the dashboard (no browser permission required)
- **Web push notifications** — browser-level push even when the tab is closed (requires user permission + service worker)
- **Multi-channel orchestration** — unified workflow triggering email + in-app + push from one call

The skill mirrors the existing `PaymentGateway` abstraction: a `NotificationProvider` interface, factory function, concrete provider implementations, and a server action with `requireAuth` + `checkRateLimit`.

## Decision Flowchart

```
What notification channels do you need?
  |
  +-- In-app only (bell icon, no push)
  |     |
  |     +-- Need self-hosting?  YES --> Novu (self-hosted)
  |     |
  |     +-- Want managed?       YES --> Engagespot or Knock (10k free volume tiers)
  |
  +-- Web push only (no in-app feed)
  |     |
  |     +-- Already using Firebase?  YES --> FCM (Google)
  |     |
  |     +-- Need free & simple?      YES --> OneSignal Free
  |
  +-- Both in-app + push + email + SMS
        |
        +-- Open-source / self-host?  YES --> Novu
        |
        +-- Managed, good DX?         YES --> Knock ($250/mo starter)
        |
        +-- Cost-sensitive?            YES --> Novu Pro ($30) or Engagespot Launch
```

**Recommended default**:
- **In-app only**: Engagespot (10k free triggers, React inbox, built-in preferences)
- **Web push only**: OneSignal Free (unlimited subscribers)
- **Multi-channel orchestration**: Novu (open-source, `@novu/api`, self-hostable) or Knock when managed preference UX matters most

**2026 watch list**:
- **Courier**: strong API-first orchestration and template tooling if your team is already message-heavy
- **SuprSend**: good fit when digesting, preference routing, and data-warehouse-first workflows matter more than bundled inbox UI

## Notification Type Breakdown

### In-App Notifications

- Shown inside your UI: bell icon, dropdown feed, unread count badge
- No browser permission required
- Delivered via WebSocket or Server-Sent Events (real-time)
- Require persistent storage (provider-managed or your own Prisma table)
- Best tools: Novu Inbox, Engagespot In-App Inbox, Knock feeds

### Web Push Notifications

- OS-level notifications even when browser is closed
- Require explicit browser permission (`Notification.requestPermission()`)
- Require a **Service Worker** (`/public/service-worker.js`) registered in the browser
- Use **VAPID keys** for authentication (Web Push Protocol)
- Limited by browser support (see FAQ)
- Best tools: OneSignal, FCM, Engagespot, Novu (push step inside a workflow)

### Multi-Channel Orchestration

- Single API call triggers notifications across email, in-app, push, SMS, chat
- Rules engine: "if user prefers email, send email; if push enabled, also push"
- Digest / batching: group 10 events into one notification
- Best tools: Novu, Knock

## Self-Hosted vs Managed

| Criterion | Self-Hosted (Novu) | Managed (Knock, OneSignal, Engagespot) |
|-----------|-------------------|----------------------------------------|
| Data control | Full | Provider-stored |
| Setup time | 1–2 days | 30 minutes |
| Ops overhead | High (Docker, Redis, MongoDB/Postgres) | None |
| Cost at scale | Infrastructure + ops | Per-message / per-trigger pricing |
| Compliance (GDPR/HIPAA) | You control | Provider BAA required |
| Open-source | Yes (Novu: MIT) | No |

## Pre-flight Scan

Before any changes:

1. Verify project root: `package.json`, `src/actions/`, `src/lib/`, `.env.sample` exist
2. Check for existing notification implementation: `src/lib/notification/`, `src/actions/notification.ts`
3. Check `public/` for existing service worker
4. Read existing patterns from `src/lib/payment/gateway.ts`
5. Record `git status --short`

## Files Created

```
src/lib/notification/
  types.ts                          # NotificationMessage + NotificationProvider interfaces
  provider.ts                       # getNotificationProvider() factory
  providers/
    mock.ts                         # console-log only
    novu.ts                         # (if novu chosen)
    onesignal.ts                    # (if onesignal chosen)
    knock.ts                        # (if knock chosen)
    engagespot.ts                   # (if engagespot chosen)
    fcm.ts                          # (if fcm chosen)
  preferences.ts                    # User preference helpers

public/
  firebase-messaging-sw.js          # FCM service worker
  OneSignalSDKWorker.js             # OneSignal web push worker
  OneSignalSDKUpdaterWorker.js      # OneSignal updater worker (legacy installs only)

src/components/
  notification-bell.tsx             # In-app bell + dropdown (shadcn/ui)
  notification-item.tsx             # Single notification row
  notification-preferences.tsx     # User preference toggles (shadcn/ui)

src/actions/notification.ts         # triggerNotification, markAsRead, getNotifications
prisma/schema.prisma                # (if using local storage) Notification model appended
```

## Existing Pattern Reference

```
src/lib/payment/gateway.ts      → src/lib/notification/provider.ts
src/lib/payment/polar.ts        → src/lib/notification/providers/novu.ts
src/actions/subscription.ts    → src/actions/notification.ts
```

## Regression Verification

After scaffolding:

```bash
npm run type-check
npm run lint
```

Verify:
- Auth and payment files unmodified
- `NOTIFICATION_PROVIDER=mock` logs to console without errors
- Service worker registered only when push provider selected
- Server action calls `requireAuth()` and `checkRateLimit()`
- Provider examples use current APIs (`@novu/api`, OneSignal `include_aliases`, FCM HTTP v1)
