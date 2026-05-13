# restaurant-ordering

QR-code menu + dine-in / takeaway ordering + table reservation + kitchen-display platform for single-outlet and small-chain restaurants. India-first, free-tier-first, mobile-and-web.

> **Status**: Phase 0 — scaffolding + parent plan + Phase-0 rules research note authored. Phases 1–N pending implementation. See [`.cursor/plans/`](.cursor/plans/) for the full roadmap.

## What this is

A reference-implementation freelance project demonstrating a complete production-grade restaurant-ordering platform on the same architectural template as [LotusGift v2](https://github.com/goldr0g3r/lotusgift) — modular-monolith NestJS + Next.js + Expo, Zod-first APIs, Better-Auth, transport-agnostic Outbox event bus, tier-gated test coverage, WCAG 2.2 AA, free-tier-first hosting.

## Who it's for

- **Diners** — scan a QR at their table, browse menu, order, pay via UPI/card, track preparation, optionally reserve a table in advance.
- **Restaurant owners** — manage menu + inventory + offers + reservations + revenue dashboard from the web; on-the-go management from the Expo app.
- **Kitchen staff** — replace the thermal-printer KOT workflow with a tablet-based kitchen-display app (Expo) that shows incoming orders, ticks items off, and updates prep status back to diners.
- **Waiters** — take walk-in dine-in orders from a handheld Expo app (replaces paper notepad).

## Architecture (high level)

```
Diner phone (web) ──┐
Owner browser ──────┤            Vercel (4 Next.js apps)
Kitchen tablet ─────┤────► CDN ──────────► nginx ──► apps/api-gateway
Waiter phone ───────┤                                  │
Owner phone (app) ──┘                                  ├─► services/auth
                                                       ├─► services/menu
                                                       ├─► services/order
                                                       ├─► services/kitchen
                                                       ├─► services/payment
                                                       ├─► services/reservation
                                                       └─► … (see plan §3)

                                                       ├─► MongoDB Atlas M0 (Mumbai)
                                                       ├─► Upstash Redis (Mumbai)
                                                       ├─► Cloudflare R2 (menu images)
                                                       ├─► Razorpay (UPI/cards)
                                                       └─► WhatsApp Cloud / MSG91 (order updates)
```

Full mermaid diagram + per-service spec in [`.cursor/plans/`](.cursor/plans/).

## Tech stack (verified at scaffold time)

- **Backend**: NestJS 11 (modular monolith) + nestjs-zod + Mongoose 8 + Better-Auth + Kubb 3.
- **Web frontend**: Next.js (latest stable) + React + CSS Modules + Sass + Radix Primitives + TanStack Query.
- **Mobile**: Expo (managed workflow, React Native) — 3 apps: `mobile-kitchen`, `mobile-waiter`, `mobile-owner`.
- **Auth**: Better-Auth with Mongo adapter + Passkey + Phone OTP (via MSG91).
- **Data**: MongoDB Atlas M0 (3 Atlas Search indexes allocated) + Upstash Redis (cache + reservations TTL + rate limit).
- **Payments**: Razorpay (UPI / cards / netbanking / wallets / Razorpay Route for multi-outlet split).
- **Storage**: Cloudflare R2 (menu images + receipts).
- **Notifications**: Resend (email) + MSG91 (SMS) + WhatsApp Cloud API.
- **Observability**: Sentry + Grafana Cloud + PostHog Cloud EU.
- **Hosting**: Oracle Cloud Always Free A1.Flex (Mumbai) for backend + Vercel Hobby for 2 web apps; Expo EAS for mobile builds.

All version pins captured per-phase via `pnpm ls --depth=0` per [`always-latest-docs`](.cursor/rules/always-latest-docs.mdc).

## Repo layout (target, after Phase 0 PR-1 scaffolding)

```
restaurant-ordering/
├── apps/
│   ├── api-gateway/               # NestJS modular-monolith host
│   ├── web-diner/                 # Next.js — diner-facing
│   ├── web-owner/                 # Next.js — owner dashboard
│   ├── mobile-kitchen/            # Expo — kitchen display
│   ├── mobile-waiter/             # Expo — handheld order capture
│   └── mobile-owner/              # Expo — owner-on-the-go
├── services/                      # Nest libraries (modular monolith)
│   ├── auth-service/
│   ├── menu-service/
│   ├── order-service/
│   ├── kitchen-service/
│   ├── reservation-service/
│   ├── payment-service/
│   ├── inventory-service/
│   ├── promotions-service/
│   ├── notification-service/
│   ├── tax-service/
│   ├── outlet-service/
│   ├── review-service/
│   └── insights-service/
├── packages/                      # Cross-cutting libs
│   ├── types/  validators/  events/  openapi-spec/
│   ├── database/  config/  utils/  observability/
│   ├── analytics-sdk/  feature-flags/  auth-client/  api/
│   └── design-tokens/  ui/  ui-native/
├── infrastructure/
│   ├── docker/  oracle/  github/
├── docs/
│   ├── research/                  # phase-N-*.md (retrieval-dated citations)
│   ├── design/                    # Design Discovery docs (≥2 directions per page family)
│   ├── architecture/              # dep-graph + module diagrams
│   ├── adr/                       # MADR-format Architecture Decision Records
│   └── runbooks/                  # ops runbooks (oracle-deploy, scaling-up, etc.)
├── .cursor/                       # rules + agents + plans + skills
├── .github/                       # workflows + issue templates + CODEOWNERS
├── AGENTS.md
├── CLAUDE.md
└── README.md
```

## Quick start (after Phase 0 scaffolding is complete)

```bash
pnpm install
docker compose -f infrastructure/docker/docker-compose.yml up -d  # Mongo + Redis + Mailpit + OTEL collector
pnpm dev                                                            # Turborepo task — runs all apps
pnpm test                                                           # All unit + integration tests
pnpm e2e                                                            # Playwright (web) + Detox/Maestro (mobile)
```

## Contributing

Workflow follows the LotusGift v2 sub-plan + status-sync convention:
1. Draft sub-plan in `.cursor/plans/<todo-id>_*.plan.md`.
2. Deep research → `docs/research/phase-<N>-*.md` with retrieval-dated citations.
3. Implementation PR following the parent plan's phase order.
4. Phase-acceptance PR closes the phase.

See `.cursor/plans/` for the active todo list.

## License

MIT (pending — to be added in Phase 0 PR-3).
