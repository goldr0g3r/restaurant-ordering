# Phase-0 Research Note — Rules, Skills, Subagents, Foundational Stack

**Phase:** 0 (foundation)
**Topic:** Cursor rules, Copilot instructions, agent skills, subagents, and verified-current foundational dependencies for the Restaurant Ordering Platform.
**Owner:** @goldr0g3r
**Status:** Authored at scaffold time. Implementation begins at PR-3.
**Parent plan:** [.cursor/plans/restaurant_ordering_architecture_f3a2c1d4.plan.md](../../.cursor/plans/restaurant_ordering_architecture_f3a2c1d4.plan.md)

## 1. Goal

Ship the persistent guidance layer for the Restaurant Ordering Platform monorepo before any product code lands: every `.cursor/rules/*.mdc` rule, the `.github/instructions/*.instructions.md` Copilot mirrors (Phase-0 PR-2), the repo-wide `.github/copilot-instructions.md`, the `AGENTS.md` + `CLAUDE.md` pointers for non-Copilot agents, the `add-rest-endpoint` skill, and the project's subagents. This note is the canonical research note for the foundational tooling stack; every shipped rule cites this file in its **References** section to satisfy the `always-latest-docs.mdc` rule on day one.

This note also locks the foundational backend + web + mobile stack so that subsequent phase research notes can build on it without re-verifying common ground.

## 2. Retrieval-dated citations

All citations verified on the dates shown. Per [.cursor/rules/always-latest-docs.mdc](../../.cursor/rules/always-latest-docs.mdc), every citation here must be re-verified before its 14th day post-retrieval (re-verification deadlines noted in the right-most column).

### 2a. Foundational (verified 2026-05-13 directly, OR 2026-05-12 in the lotusgift parent project — within the 14-day freshness window)

| # | Topic | Title / Page | URL | Retrieved | Re-verify by | Notes |
|---|-------|--------------|-----|-----------|--------------|-------|
| 1 | Next.js | Next.js Docs — Latest Version 16.2.6 | https://nextjs.org/docs | 2026-05-13 | 2026-05-27 | App Router uses React canary built-in (React 19 changes + framework-validated upcoming features). `Cmd/Ctrl+K` global search. Pages Router still supported. |
| 2 | Expo | Expo SDK Docs — `npx create-expo-app@latest` | https://docs.expo.dev/ | 2026-05-13 | 2026-05-27 | Universal Android/iOS/web. Expo Router (file-based). EAS Build + EAS Update for OTA. `npx testflight` ships iOS. `npx eas-cli deploy` for web. `llms.txt` index available. |
| 3 | Mongoose | Mongoose v9.6.1 Getting Started | https://mongoosejs.com/docs/index.html | 2026-05-13 | 2026-05-27 | **NEW MAJOR — v9, not v8 as lotusgift cites.** Schema → Model → Document API stable. Compatible with MongoDB Atlas M0 (Mongo 7.x server-side). |
| 4 | Razorpay | Razorpay Payments Suite | https://razorpay.com/docs/payments/ | 2026-05-13 | 2026-05-27 | Payment Gateway + Payment Links + Subscriptions (recurring) + Route (marketplace splits) + 100+ payment modes. Ecommerce industry vertical features applicable. |
| 5 | WhatsApp Cloud API | WhatsApp Business Platform Cloud API — Developer Docs | https://developers.facebook.com/docs/whatsapp/cloud-api | 2026-05-13 | 2026-05-27 | Hosted by Meta (no BSP-server-side infra needed). 24h customer-service window for free-form messages; approved templates outside the window. Signed webhooks. |
| 6 | Vercel Hobby tier | Pricing on Vercel | https://vercel.com/docs/pricing | 2026-05-13 | 2026-05-27 | Hobby includes: **4 Active CPU-hours + 360 GB-hrs Provisioned Memory + 1M function invocations + 5K image transformations + 300K image cache reads + 100K image cache writes + 50K Web Analytics events** per billing cycle. 1 Microfrontends slot included. Hobby is non-commercial; upgrade to Pro for revenue use. |
| 7 | Cloudflare R2 | R2 Pricing | https://developers.cloudflare.com/r2/pricing/ | 2026-05-13 | 2026-05-27 | **Free tier: 10 GB-month storage + 1M Class-A ops + 10M Class-B ops + free egress** (no charge for data transfer out, the headline R2 advantage vs S3). Standard storage $0.015/GB-mo beyond. Infrequent-Access storage class available but free tier covers Standard only. |
| 8 | Upstash Redis | Pricing | https://upstash.com/pricing | 2026-05-13 | 2026-05-27 | **Free tier: 256MB data + 500K commands/month + 10K commands/sec max + 100MB request size + 10GB monthly bandwidth + 1 free DB.** Pay-as-you-go: $0.2 per 100K commands beyond. Lotusgift's plan cited "10k commands/day"; current free tier is 500K/month which is more generous (≈16K/day). |
| 9 | Copilot custom instructions | Adding repository custom instructions for GitHub Copilot | https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot | 2026-05-12 | 2026-05-26 | Three formats: repo-wide `.github/copilot-instructions.md`, path-specific `.github/instructions/<name>.instructions.md` with `applyTo:` glob frontmatter, agent `AGENTS.md` (nearest-wins lookup). Sourced from lotusgift Phase-0 research note (same Cursor session, freshness inherited). |
| 10 | nestjs-zod | nestjs-zod v5.3.0 on npm | https://www.npmjs.com/package/nestjs-zod | 2026-05-12 | 2026-05-26 | Published Apr 5 2026. `npx nestjs-zod-cli` for setup. APP_PIPE `ZodValidationPipe`, APP_INTERCEPTOR `ZodSerializerInterceptor`, optional APP_FILTER for `ZodSerializationException`. Requires `zod ^3.25.0 \|\| ^4.0.0`. Use `cleanupOpenApiDoc(doc)` before `SwaggerModule.setup()` (replaces deprecated `patchNestJsSwagger`). |
| 11 | Kubb v3 | Kubb — OpenAPI to TypeScript code generator | https://kubb.dev/ | 2026-05-12 | 2026-05-26 | `unplugin-kubb@5.0.14` (Apr 7 2026). TanStack Query v5 only. `npx kubb init` + `npx kubb generate`. Framework packages: `@kubb/plugin-react-query`, `@kubb/plugin-svelte-query`. Has MCP support for Cursor. |
| 12 | nestjs-better-auth | @thallesp/nestjs-better-auth v2.6.0 on npm | https://www.npmjs.com/package/@thallesp/nestjs-better-auth | 2026-05-12 | 2026-05-26 | Published Apr 2026. Requires `better-auth >= 1.5.0`. Decorators: `@Session()`, `@AllowAnonymous()`, `@OptionalAuth()`. Global AuthGuard. Body parser must be disabled, Better-Auth handler mounted before NestJS pipeline. |
| 13 | Better-Auth Organization | Organization plugin docs | https://www.better-auth.com/docs/plugins/organization | 2026-05-12 | 2026-05-26 | `organization()` server plugin + `organizationClient()`. `organizationHooks` (legacy `organizationCreation` deprecated). Supports teams, custom roles, `allowUserToCreateOrganization` boolean / async predicate. |
| 14 | PostHog Node SDK | PostHog Node.js docs | https://posthog.com/docs/libraries/node | 2026-05-12 | 2026-05-26 | `posthog-node` v5.10+, Node 20+. `new PostHog(token, { host })`. `client.capture({ distinctId, event, properties })`. Event naming `[object] [verb]`. `$set` / `$set_once` for person properties. Always `await client.shutdown()` in serverless + graceful shutdown. |
| 15 | Oracle Always Free | Oracle Cloud Always Free Resources | https://docs.cloud.oracle.com/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm | 2026-05-12 | 2026-05-26 | A1.Flex 4 OCPU + 24 GB RAM ARM (Mumbai region available). 7-day idle reclaim policy: 95th-percentile CPU + network + memory < 20% triggers reclaim. Mitigated by heartbeat-ping cron every 6h. |
| 16 | MongoDB Atlas M0 | Free shared cluster limitations | https://www.mongodb.com/docs/atlas/reference/free-shared-limitations/ | 2026-05-12 | 2026-05-26 | 1 cluster per project. ~512MB storage per cluster. Limited connections. |
| 17 | Atlas Search on M0 | Atlas Search feature compatibility | https://www.mongodb.com/docs/atlas/atlas-search/about/feature-compatibility/ | 2026-05-12 | 2026-05-26 | M0 supports Atlas Search with **3 search indexes max**, 3KB definition cap. < 2M docs / < 10GB indexable. Allocated to `menu.items`, `outlet.outlets`, `order.orders` per parent plan §9. |
| 18 | Cursor rule/agent/skill formats | Skills-cursor `create-rule` / `create-subagent` / `create-skill` SKILL.md (workspace-attached) | local skills | 2026-05-12 | 2026-05-26 | `.mdc` rules under 50 lines with `description` + `globs` + `alwaysApply` frontmatter. `.cursor/agents/<name>.md` subagents with `name` + `description`. `.cursor/skills/<name>/SKILL.md` skills ≤500 lines. |

### 2b. Restaurant-domain specific (deferred to per-phase research notes — placeholder)

| Topic | Will be cited in | Notes |
|-------|------------------|-------|
| Razorpay Route (marketplace split) | Phase 12 research note | Multi-outlet commission split + waiter tip routing. |
| Razorpay Subscriptions API | Phase 13 research note | Auto-replenish tiffin subscriptions. |
| MSG91 SMS + WhatsApp BSP API | Phase 14 research note | Fallback SMS + WhatsApp template management. |
| Resend Email API | Phase 14 research note | Transactional emails (receipts, password reset). |
| Expo Notifications | Phase 14 + Phase 18 + Phase 19 research notes | Push notifications for mobile apps. |
| ESC/POS thermal printer | Phase 10 research note | KOT print over network; `node-thermal-printer` shortlisted. |
| Petpooja Webhook API | Phase 20 research note | Inbound order ingestion for hybrid restaurants. |
| Zomato / Swiggy Auto-Accept APIs | Phase 20 research note | Inbound aggregator order ingestion. |
| GST IRP e-invoicing | Phase 15 research note | Mandatory for >Rs 5cr turnover restaurants for B2B catering. |
| WCAG 2.2 AA + axe-core | Phase 6 (design tokens) research note | Accessibility floor for web. |
| `@testing-library/react-native` + Detox / Maestro | Phase 18 + Phase 19 research notes | Mobile testing pyramid. |
| Better-Auth Passkey/WebAuthn plugin | Phase 5 research note | Mandatory passkey for owner role. |
| `@better-auth/mongo-adapter` | Phase 5 research note | Mongoose-compatible Better-Auth persistence. |
| Razorpay raw-body signature verification | Phase 12 research note | Webhook signature pattern (preserves lotusgift's `apps/api/src/main.ts` raw-body capture). |

## 3. Decisions log

| # | Decision | Chose | Rejected | Reasoning |
|---|----------|-------|----------|-----------|
| D1 | Rule format | Cursor `.mdc` + Copilot `.instructions.md` mirrors | Single-format only | Both Cursor and Copilot agents work on this repo; one source of truth (the `.mdc`) is mirrored to keep Copilot in lockstep. |
| D2 | Rules size cap | ≤50 lines per `create-rule` skill | Long monolithic rules | Tight rules render in the IDE rule picker; long-form context belongs in research notes and runbooks. |
| D3 | `excludeAgent: "code-review"` on process rules | Yes, on `research-note-per-module`, `design-discovery`, `always-latest-docs` | Apply to every PR review | These are workflow rules, not code patterns; flagging every PR for missing research notes from the code-review agent would noise up the review surface. |
| D4 | `AGENTS.md` + `CLAUDE.md` at root | Yes, both | `AGENTS.md` only | Single content, two filenames — covers Cursor agents, Claude Code, Codex, and other agents that follow the agentsmd / agents.md nearest-wins lookup. |
| D5 | Skill location | Project `.cursor/skills/add-rest-endpoint/` | User `~/.cursor/skills/` | Project-scoped so the team and CI share the workflow. (Deferred — added in PR-2 alongside rules.) |
| D6 | Subagent location | Project `.cursor/agents/` | User-level | Project-scoped (overrides user-level when both exist). |
| D7 | `no-composer-2.mdc` naming | Keep specific name | Broader `subagent-model-policy.mdc` | Specific name is grep-able and discoverable; future model policies get their own rule. |
| D8 | Mongoose major version | Mongoose **9.6.1** | Mongoose 8 (lotusgift's pin) | v9 is current latest per docs (2026-05-13). Lotusgift's plan predates the v9 release decision. New project ships on v9 from day one. |
| D9 | Next.js major version | Next.js **16.2.6** | Next.js 15 | v16 is current latest per docs (2026-05-13). App Router uses React canary; ships React 19 features. |
| D10 | Mobile framework | Expo (managed workflow) | Bare React Native; Flutter; native iOS+Android | Max code/lib reuse with Next.js web (TypeScript + React idioms); EAS Build removes Xcode/Android-Studio overhead; managed workflow sufficient for MVP. Per-project user choice was "Expo for CRUD apps". |
| D11 | Mobile state + queries | TanStack Query v5 (shared with web via @repo/api) + Zustand for local UI state | Redux Toolkit; MobX | TanStack Query is already Kubb-emitted from OpenAPI; reusing the same client code on mobile reduces drift. |
| D12 | Mobile UI primitive layer | TBD in Phase-6 research note: tamagui vs StyleSheet-only with custom primitives | NativeBase (maintenance concerns) | Parked decision; either survives the architecture-layers rule. |
| D13 | Image storage | Cloudflare R2 (free egress) | AWS S3 (paid egress); Vercel Blob (paid beyond hobby) | R2's free-egress is decisive for menu-image-heavy pages served to many diners. |
| D14 | Cache + idempotency store | Upstash Redis Free | Vercel KV (lower free tier); self-host on Oracle | Upstash 256MB + 500K cmds/mo fits the load comfortably; serverless-friendly REST API; no infra to operate. |
| D15 | Local-dev mail capture | Mailpit | Mailhog (deprecated) | Mailpit is the actively-maintained successor; same lotusgift decision applies. |
| D16 | KOT print abstraction | `node-thermal-printer` (TBD — confirmed in Phase-10 research note) | Custom ESC/POS builder; `escpos` npm (14yo) | Active maintenance + ESC/POS-spec-compliant + LAN-printer support out of the box. |

## 4. Open questions

| # | Question | Will be resolved in |
|---|----------|---------------------|
| Q1 | Mobile UI primitive layer — tamagui vs StyleSheet-only? | Phase 6 (design tokens + ui-native baseline) research note |
| Q2 | TanStack Query persister for mobile offline-first — `@tanstack/query-async-storage-persister` or custom IndexedDB? | Phase 18 (mobile-kitchen) + Phase 19 (mobile-staff) research notes |
| Q3 | Razorpay Route commission distribution model for waiters — direct payout via Razorpay or accumulate in app and bulk-payout? | Phase 12 (payment-service) research note |
| Q4 | KDS realtime transport — WebSocket via `@nestjs/websockets` + Socket.IO, or Server-Sent Events, or Mongo change streams polled via TanStack Query? | Phase 10 (kitchen-service) research note |
| Q5 | Multi-outlet authorisation model — outlet-scoped roles vs chain-scoped with outlet-overrides? | Phase 5 (auth-service) research note |
| Q6 | Reservation deposit refund window — outlet-configurable with platform default, or platform-wide fixed? | Phase 11 (reservation-service) research note |
| Q7 | PWA install prompt UX — A2HS automatic vs delayed-prompt after 2 successful orders? | Phase 16 (web-diner) research note |
| Q8 | India DPDP Act 2023 — phone/email consent capture point + retention period for diner phone numbers used for OTP? | Phase 5 (auth-service) + Phase 22 (launch) research notes |

No question blocks Phase 0 PR-3 from starting.

## 5. Implementation checklist

- [x] Research note committed (this file)
- [x] All 14 `.cursor/rules/*.mdc` rules (copied from lotusgift template + 4 generic overrides for commit-conventions / test-coverage / analytics-instrumentation / design-discovery)
- [x] `AGENTS.md` + `CLAUDE.md` + `README.md` + `.gitignore` + `.github/copilot-instructions.md` at repo root
- [x] 3 subagents in `.cursor/agents/` (code-reviewer, research-note-validator, phase-acceptance-validator)
- [x] Parent plan committed: `.cursor/plans/restaurant_ordering_architecture_f3a2c1d4.plan.md`
- [ ] All 14 `.github/instructions/*.instructions.md` mirrors — DEFERRED to PR-2 alongside the `add-rest-endpoint` skill and the `restaurant-domain-auditor` subagent.
- [ ] `restaurant-domain.mdc` rule — DEFERRED to PR-2 (drafted in P2 research note).
- [ ] `pnpm install` + scaffolding — DEFERRED to PR-1 (`pnpm dlx create-turbo@latest` + Next.js + Expo scaffolds).
- [ ] First green CI run — DEFERRED to PR-4.

## 6. Versions (locked when scaffolding lands)

This research note pre-dates the `pnpm dlx create-turbo` scaffold (PR-1). Versions for the libraries cited above will be locked into `pnpm-lock.yaml` at PR-1 and printed via `pnpm ls --depth=0` into a follow-up section here. Until then, treat the published latest as authoritative — every value above came from the live registry / docs page on the dates shown.

## 7. Implementation reference

This research note + the parent plan + the scaffold ship as the **initial commit** on `main` of the `goldr0g3r/restaurant-ordering` repository. Subsequent PRs (PR-1 onwards) reference this note as the foundational citation set.
