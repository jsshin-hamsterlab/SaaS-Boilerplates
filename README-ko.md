# Claude Code를 위한 SaaS 워크플로우 보일러플레이트

[English](./README.md)

SaaS 애플리케이션 구축 과정을 단계별로 안내하는 **21개의 Claude Code skill**(슬래시 커맨드) 모음입니다. 코드 생성기가 아니라, Claude Code가 페어 프로그래밍 파트너로서 서비스를 비교하고, 설정 코드를 작성하고, 통합을 검증해주는 **대화형 워크플로우 시스템**입니다.

## 이 프로젝트가 하는 일

기존 보일러플레이트는 스타터 코드 폴더를 줍니다. 이 프로젝트는 **구조화된 워크플로우**를 줍니다:

- 각 skill (`/saas-billing`, `/saas-email`, `/saas-analytics`, ...)은 Claude Code 슬래시 커맨드입니다
- skill을 실행하면 대화형 세션이 시작됩니다: 서비스 비교 → 설정 가이드 → 코드 예제 → 마이그레이션 경로
- skill은 **추가 방식(additive)** — 기존 코드베이스 위에 하나씩 적용합니다
- 모든 skill에는 통합이 실제로 작동하는지 확인하는 검증 단계가 포함되어 있습니다

## 기술 스택

Skill은 **Next.js 16 + TypeScript** 스택을 기준으로 하지만, **각 skill을 통해 다양한 서비스 프로바이더를 비교하고 선택**할 수 있습니다:

| 영역 | 기본값 | Skill을 통한 선택지 |
|------|--------|-------------------|
| 프레임워크 | [Next.js 16](https://nextjs.org/) (App Router) | — |
| 인증 + DB | [Supabase](https://supabase.com/) | Firebase, Neon (`/saas-infra`) |
| ORM | [Prisma 6](https://www.prisma.io/) | — |
| 결제 | [Polar](https://polar.sh/) | Stripe, Paddle, Lemon Squeezy, Creem, Chargebee (`/saas-billing`) |
| Rate Limiting | [Upstash](https://upstash.com/) Redis | Momento, Arcjet (`/saas-infra`, `/saas-security`) |
| UI | [Tailwind CSS](https://tailwindcss.com/) + [shadcn/ui](https://ui.shadcn.com/) | — |

`/saas-initialize`를 실행하면 대화형으로 핵심 스택을 선택할 수 있습니다. 각 skill은 대안을 비교하고 필요시 전환하는 과정을 안내합니다.

---

## 빠른 시작

### 사전 요구사항

| 도구 | 설치 |
|------|------|
| Claude Code | `npm install -g @anthropic-ai/claude-code` |

### 사용법

```bash
# 1. 스킬 라이브러리 클론
git clone <repository-url>
cd saas-boilerplate

# 2. Claude Code에서 열기
claude

# 3. 대화형으로 스택 선택
/saas-initialize

# 4. 맞춤 설정 순서 확인
/saas-init
```

또는, `.claude/skills/` 폴더를 기존 프로젝트에 복사하여 사용할 수도 있습니다.

---

## Claude Code Skills

이 프로젝트를 Claude Code에서 열고 슬래시 커맨드로 skill을 실행하세요.

### 사용 방법

1. `/saas-init`을 실행하여 SaaS 타입에 맞는 설정 순서를 추천받습니다
2. skill을 하나씩 실행합니다: `/saas-billing`, `/saas-email`, `/saas-analytics` 등
3. 각 skill이 안내합니다: 서비스 비교 → 설정 → 코드 예제 → 검증
4. diff를 확인하고, 검증을 실행한 뒤, 다음 skill로 넘어갑니다

### 안전 원칙

- 모든 skill은 변경 전에 프로젝트 상태를 스캔합니다
- 변경은 **추가 방식(additive-only)** — 기존 로직을 삭제하지 않습니다
- 파일 수정 시 회귀 검증과 롤백 절차가 함께 제공됩니다
- skill은 독립적으로 동작하되, 일부는 소프트 의존성이 있습니다

### 사용 가능한 Skill (21개)

각 standard skill 폴더는 8개의 문서를 포함합니다: `SKILL.md`, `overview.md`, `comparison.md`, `examples.md`, `setup-guide.md`, `migration.md`, `pricing.md`, `faq.md`

Meta skill (`saas-init`, `saas-status`)은 read-only 어드바이저로 파일을 수정하지 않습니다.

#### 인프라 & 핵심

| 커맨드 | 목적 | 서비스 비교 |
|--------|------|------------|
| `/saas-infra` | BaaS, Rate Limiting, 오브젝트 스토리지 설정 | Supabase, Firebase, Neon, Upstash, R2, S3 |
| `/saas-billing` | 구독 결제 및 웹훅 구성 | Stripe, Polar, Lemon Squeezy, Paddle, Creem, Chargebee |

#### 기능 추가

| 커맨드 | 목적 | 서비스 비교 |
|--------|------|------------|
| `/saas-email` | 트랜잭셔널 이메일 | Resend, AWS SES, SendGrid, Postmark, Mailgun, Plunk |
| `/saas-team` | 팀/조직 + RBAC | Custom Prisma, CASL, Permit.io, WorkOS, Clerk |
| `/saas-admin` | 관리자 대시보드 | Custom shadcn/ui, AdminJS, React Admin, Refine, Retool |
| `/saas-i18n` | 다국어 지원 | next-intl, Paraglide, Lingui, react-intl, Tolgee |
| `/saas-notification` | 푸시/인앱 알림 | Novu, OneSignal, FCM, Knock, Engagespot |
| `/saas-search` | 전문 검색 | Algolia, Meilisearch, Typesense, Orama, PostgreSQL FTS |

#### 최적화 & 운영

| 커맨드 | 목적 | 서비스 비교 |
|--------|------|------------|
| `/saas-analytics` | 제품 분석 | Mixpanel, Amplitude, PostHog, GA4, Plausible, Umami |
| `/saas-monitoring` | 에러 추적 & 모니터링 | Sentry, Datadog, Axiom, BetterStack, Highlight |
| `/saas-seo` | SEO 최적화 | Metadata API, next-sitemap, OG images, schema.org |
| `/saas-caching` | 캐싱 전략 | Upstash Redis, Dragonfly, Next.js ISR/PPR, CDN |
| `/saas-api-design` | API 패턴 구성 | REST Route Handlers, tRPC, GraphQL Yoga, OpenAPI |
| `/saas-background-jobs` | 백그라운드 작업 처리 | Inngest, Trigger.dev, BullMQ, QStash, Quirrel |
| `/saas-feature-flags` | 피처 플래그 관리 | LaunchDarkly, Flagsmith, PostHog, Statsig, Vercel Edge Config |

#### 개발 라이프사이클

| 커맨드 | 목적 | 도구 비교 |
|--------|------|----------|
| `/saas-testing` | 테스트 인프라 구성 | Vitest, Jest, Playwright, Cypress, MSW, Testing Library |
| `/saas-security` | 보안 강화 | CSP, CORS, OWASP, Arcjet, Supabase RLS, dependency audit |
| `/saas-ci-cd` | CI/CD 파이프라인 | Vercel, GitHub Actions, Docker, Coolify, Railway |

#### Meta

| 커맨드 | 목적 |
|--------|------|
| `/saas-initialize` | 대화형 스택 선택기 — BaaS, 결제, Rate Limiting을 질문하고 CLAUDE.md 업데이트 + .env.local 생성 |
| `/saas-init` | SaaS 타입별(B2B, B2C, DevTool, Marketplace, Internal) 맞춤 설정 순서 추천 |
| `/saas-status` | 코드베이스를 스캔하여 이미 적용된 skill 리포트 |

### 추천 실행 순서

먼저 `/saas-initialize`로 핵심 스택을 선택하고, `/saas-init`으로 SaaS 타입에 맞는 실행 순서를 추천받으세요.

일반적인 권장 순서:

0. `/saas-initialize` — 핵심 스택 선택 (BaaS, 결제, Rate Limiting)
1. `/saas-infra` — 데이터베이스, 캐싱, 스토리지
2. `/saas-billing` — 결제 시스템
3. `/saas-email`, `/saas-team`, `/saas-admin` — 핵심 기능
4. `/saas-i18n`, `/saas-notification`, `/saas-search` — 추가 기능
5. `/saas-analytics`, `/saas-monitoring`, `/saas-seo` — 운영 최적화
6. `/saas-caching`, `/saas-api-design`, `/saas-background-jobs`, `/saas-feature-flags` — 고도화
7. `/saas-testing`, `/saas-security`, `/saas-ci-cd` — 개발 라이프사이클

skill은 대부분 독립적이지만, 일부가 공유 파일(`middleware.ts`, `prisma/schema.prisma`, `layout.tsx`)을 수정합니다. 한 번에 하나씩 적용하고 매번 `npm run type-check`로 확인하세요.

전체 의존성 그래프와 SaaS 타입별 상세 순서는 `.claude/skills/README.md`를 참고하세요.

---

## 각 Skill의 구성

모든 skill은 8개의 문서를 포함하는 자기 완결형 지식 팩입니다:

| 파일 | 내용 |
|------|------|
| **SKILL.md** | Claude Code skill 정의 — 사전 검사, 단계별 워크플로우, 검증, 롤백 |
| **overview.md** | 아키텍처 개요, 의사결정 트리, 트레이드오프 분석 |
| **comparison.md** | 서비스/라이브러리 비교표 (2025-2026 가격 포함) |
| **examples.md** | 이 프로젝트 스택 기준 프로덕션 코드 예제 |
| **setup-guide.md** | 단계별 통합 가이드 |
| **migration.md** | 다른 프로바이더 또는 기존 구현에서의 마이그레이션 경로 |
| **pricing.md** | 비용 모델링 및 가격 티어 분석 |
| **faq.md** | 자주 묻는 질문과 엣지 케이스 |

---

## 프로젝트 구조

```
.claude/
└── skills/
    ├── README.md                  # Skill 카탈로그 + 의존성 그래프
    ├── CONTRIBUTING.md            # Skill 작성 가이드
    ├── _template/                 # 새 skill 생성용 템플릿
    ├── saas-initialize/           # Meta: 대화형 스택 선택기
    ├── saas-init/                 # Meta: 맞춤 설정 어드바이저
    ├── saas-status/               # Meta: 적용된 skill 스캐너
    ├── saas-infra/                # BaaS, Rate Limiting, 스토리지
    ├── saas-billing/              # 구독 결제
    ├── saas-email/                # 트랜잭셔널 이메일
    ├── saas-team/                 # 팀/조직 + RBAC
    ├── saas-admin/                # 관리자 대시보드
    ├── saas-i18n/                 # 다국어 지원
    ├── saas-notification/         # 푸시/인앱 알림
    ├── saas-search/               # 전문 검색
    ├── saas-analytics/            # 제품 분석
    ├── saas-monitoring/           # 에러 추적 + 모니터링
    ├── saas-seo/                  # SEO 최적화
    ├── saas-caching/              # 캐싱 전략
    ├── saas-api-design/           # API 패턴
    ├── saas-background-jobs/      # 백그라운드 작업 처리
    ├── saas-feature-flags/        # 피처 플래그 관리
    ├── saas-testing/              # 테스트 인프라
    ├── saas-security/             # 보안 강화
    └── saas-ci-cd/                # CI/CD 파이프라인
```

각 standard skill 폴더는 8개의 파일을 포함합니다: `SKILL.md`, `overview.md`, `comparison.md`, `examples.md`, `setup-guide.md`, `migration.md`, `pricing.md`, `faq.md`.

---

## Skill 기여하기

skill 작성 가이드, 네이밍 규칙, 파일 구조 요구사항은 `.claude/skills/CONTRIBUTING.md`를 참고하세요.

skill 템플릿은 `.claude/skills/_template/`에 있습니다.

---

## 라이선스

MIT
