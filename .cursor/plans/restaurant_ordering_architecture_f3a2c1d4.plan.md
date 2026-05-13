---
name: Restaurant Ordering Platform — Architecture & Phase Plan
overview: Greenfield institution-grade reference build of a multi-outlet restaurant ordering, kitchen-display, reservation, and back-office platform. India-first deployment on the same modular-monolith template as LotusGift v2 (NestJS 11 + nestjs-zod + Better-Auth + Mongoose 9 + Outbox + Atlas M0 + Oracle Always Free + Vercel Hobby + Razorpay + WhatsApp Cloud + Expo). Mobile + web stacks both covered. Verified-current 2026-05-13 dependency citations.
todos:
  - id: p0-scaffold
    content: "PR-1 chore(scaffold): pnpm dlx create-turbo@latest with-nestjs scaffolding. Rename root NestJS app to apps/api-gateway. Add 2 Next.js apps via pnpm dlx create-next-app@latest apps/web-diner + apps/web-admin (both --app --typescript --src-dir --import-alias '@/*' --no-tailwind --use-pnpm). Add 2 Expo apps via npx create-expo-app@latest apps/mobile-kitchen + apps/mobile-staff. Generate 14 empty Nest libraries via nest g library <name> for auth-service through integration-service. Generate empty packages via pnpm dlx tsx scripts/scaffold-package.ts. CLI captures latest stable versions. NO hand-rolled package.json / tsconfig — CLI only. Acceptance: pnpm build + pnpm lint pass; api-gateway and web-diner both return 200 on smoke."
    status: pending
  - id: p0-rules
    content: "PR-2 chore(rules): commit all .cursor/rules/*.mdc (14 rules, lotusgift template minus corporate-gifting-domain.mdc) + restaurant-specific rule restaurant-domain.mdc (KOT routing invariants, order-state-machine completeness, kitchen-station fan-out, reservation no-show grace period, multi-outlet collection-namespacing). Mirror in .github/instructions/. Add skill add-rest-endpoint (NestJS REST + Zod + Kubb). All 5 subagents from lotusgift mirror + restaurant-domain-auditor. COMPLETED at scaffold time — this PR is the codified commit."
    status: completed
  - id: p0-docs
    content: "PR-3 docs(architecture): README rewrite + docs/architecture/dep-graph.svg + ADR-001..ADR-008 (India launch + Razorpay + Petpooja-or-DIY POS decision; NestJS REST not tRPC; modular-monolith-first; Oracle Mumbai + Vercel; Atlas Search M0 budget; multi-outlet table-layout model; KDS station routing model; reservation deposit policy)."
    status: pending
  - id: p0-ci
    content: "PR-4 ci: .github/workflows (ci.yml + pr-title.yml + secret-scan.yml + dependency-review.yml + dep-cruiser.yml + openapi-drift.yml skeleton + atlas-search-mapping-drift.yml skeleton + restaurant-domain.yml + free-tier-burn.yml weekly cron + release.yml) + issue templates + PR template + CODEOWNERS + branch-protection JSON. deploy-oracle.yml ships in PR-7; deploy-vercel.yml at P16; eas-build.yml at P18."
    status: pending
  - id: p0-dev-stack
    content: "PR-5 feat(infra): infrastructure/docker/docker-compose.yml for local dev (Mongo + Redis + Mailpit + OTEL collector + a thermal-printer emulator container for KOT smoke tests)."
    status: pending
  - id: p0-design
    content: "PR-6 docs(design)+feat(design-tokens)+feat(ui)+feat(ui-native): docs/design/DESIGN.md (Restaurant palette — appetite-warm greens + accent terracotta + ink — voice + 6-section design-system source-of-truth) + @repo/design-tokens (Style Dictionary v5 emits tokens.scss + tokens.css + tokens.ts + tokens.native.ts for Expo). @repo/ui baseline on Radix + Sonner + lucide-react + CSS Modules. @repo/ui-native baseline on react-native primitives + tamagui-or-stylesheet (decide in research note). 30 vitest-axe per-component a11y assertions on web. New 'a11y' CI job."
    status: pending
  - id: p0-oracle-runbook
    content: "PR-7 docs(runbook)+infra(oracle): docs/runbooks/oracle-deploy.md + infrastructure/oracle/ (docker-compose.prod.yml + nginx + Certbot + UFW + fail2ban + systemd + heartbeat-ping cron every 6h mitigating 7-day idle-reclaim + GHCR pull credentials) + .github/workflows/deploy-oracle.yml (build → push GHCR → SSH zero-downtime swap)."
    status: pending
  - id: p0-future-docs
    content: "PR-8 docs(runbook): going-to-production.md + scaling-up.md (microservice-split triggers, Atlas M0→M10 migration, PostHog self-host for India DPDP, marketplace expansion to delivery aggregators) + free-tier-burn.md + incident-response.md + backup-restore.md + oracle-quarterly-review.md + kds-printer-fallback.md (what happens when a KOT printer goes offline)."
    status: pending
  - id: p0-github-setup-runbook
    content: "PR-0a docs(runbook): create docs/runbooks/github-setup.md (visibility, PAT scopes, Projects v2, custom fields, auto-add workflow, milestones+labels, gh CLI). Same template as lotusgift."
    status: pending
  - id: p0-issues
    content: "gh CLI + GitHub MCP: 23 milestones (Phase 0 → Phase 22) + full label set + Phase-0 Research-Note + Epic + Phase-Acceptance issues + CODEOWNERS + branch protection on main."
    status: pending
  - id: p1
    content: "Phase 1: @repo/typescript-config + @repo/eslint-config + @repo/jest-config + @repo/prettier-config + @repo/vitest-config (web) + @repo/expo-config (mobile)."
    status: pending
  - id: p2
    content: "Phase 2: @repo/types + @repo/validators (Zod) + @repo/events (transport-agnostic event schemas + __schemaVersion) + @repo/openapi-spec (shared x-* extensions + RFC 9457 error envelope)."
    status: pending
  - id: p3
    content: "Phase 3: @repo/database (Mongoose 9 + collection-namespace helper) + @repo/config (env Zod schema) + @repo/utils (OutboxPort + redactor + ulid trace-id + pino logger + retry) + @repo/observability (OTEL bootstrap + RUM SDK init)."
    status: pending
  - id: p3b
    content: "Phase 3b: @repo/analytics-sdk (PostHog browser+server+native) + @repo/feature-flags (PostHog flags) + event taxonomy doc (restaurant events: order placed, order routed-to-kitchen, kot acknowledged, item ready, table reserved, no-show recorded, coupon applied, loyalty points earned, etc.)."
    status: pending
  - id: p4
    content: "Phase 4: apps/api-gateway modular-monolith shell — trace-id middleware + Upstash Redis rate-limit + helmet + CSP + Better-Auth mount point at /api/auth/* + RFC 9457 error envelope + @thallesp/nestjs-better-auth AuthGuard + @nestjs/swagger spec endpoint + Kubb codegen wired in CI → @repo/api."
    status: pending
  - id: p5
    content: "Phase 5: services/auth-service module + @repo/auth-client — Better-Auth + @better-auth/mongo-adapter + email/password + email verification + password reset + multi-session + Passkey/WebAuthn (mandatory owner/manager; optional staff) + 2FA TOTP + backup codes (mandatory owner; optional manager) + Phone OTP via MSG91 + Google social + Organization plugin (3 org types: outlet-org with self-serve+admin-approval-gate, staff-org for internal employees with kitchen/waiter/manager roles, customer-org optional for loyalty members). Single-diner anonymous QR ordering still allowed (no org). Test cross-subdomain SSO for web-diner + web-admin via cookie domain."
    status: pending
  - id: p6
    content: "Phase 6: services/outlet-service module — multi-outlet registry (geocoded address + city + pincode + lat/lng + operating hours per weekday + cuisine type + ownerType: vendor|chain forward-compat) + table layout editor (zones, table numbers, seating capacity, QR-code-per-table generation) + outlet-level settings (service-charge optional, tip-suggestion %, currency, language preferences) + staff-to-outlet assignment + cross-outlet SLA scorecard for chains."
    status: pending
  - id: p7
    content: "Phase 7: services/menu-service module — taxonomy (category / subcategory / cuisine / dietary-flags veg|non-veg|jain|vegan|gluten-free|halal|kosher / spice-level / preparation-time-minutes) + variants (size, sweetness, oil-level) + modifiers (extra cheese, no onion, less spicy) with price deltas + availability schedules (lunch-only items, weekend specials) + multi-language item names (Hindi, regional) + Cloudflare R2 image upload + outbox-publishes menu events + MongoDB Atlas Search index on menu items (facets on category/dietary/cuisine, autocomplete, fuzzy)."
    status: pending
  - id: p8
    content: "Phase 8: services/inventory-service module — ingredient master (per-outlet, with units and conversions: 1 chicken-curry serving = 250g chicken + 50g onion + 30g tomato + ...) + recipe BOM (per menu-item, joins to ingredients) + per-outlet stock ledger + per-outlet low-stock alerts based on BOM-projected depletion + dead-stock for ingredients (expiry tracking) + waste log + per-outlet inventory audit log."
    status: pending
  - id: p9
    content: "Phase 9: services/order-service module — multi-channel order model (channel: dine-in|takeaway|delivery|room-service|third-party-aggregator; for dine-in: tableId, diners count; for takeaway: pickup time; for delivery: address, delivery slot; for room-service: room number; for aggregator: external order ID + commission %) + saga orchestrator (validate inventory availability via BOM → reserve ingredients → fan out KOT to kitchen-service per station → authorise payment → handle partial-failure compensation: refund payment + release inventory + alert diner). Auto-routing to kitchen stations based on item.station (cold|hot|bar|dessert|tandoor)."
    status: pending
  - id: p10
    content: "Phase 10: services/kitchen-service module — KDS state machine (NEW → ACK → PREPARING → READY → SERVED → CANCELLED) per item + per-station view + bump-bar shortcuts + audio alerts on NEW + visual SLA indicators (item exceeds prep-time-minutes turns red) + KOT thermal-printer integration via ESC/POS over network (cloud-printable URLs for outlets without local printer) + per-station performance dashboard (avg-time-to-ready, on-time-percentage) + outbox emits kitchen.* events consumed by notification-service (diner gets WhatsApp 'order ready')."
    status: pending
  - id: p11
    content: "Phase 11: services/reservation-service module — table booking (date + time + party size + outlet + customer details + special requests) + table-availability query (joins to outlet-service table layout) + optional deposit collection via Razorpay (no-show protection) + waitlist (if requested time unavailable) + auto-confirmation via WhatsApp + reminder 24h + 2h before + no-show grace period (15min) + walk-in capture for unbooked diners + table-turnover analytics."
    status: pending
  - id: p12
    content: "Phase 12: services/payment-service module — Razorpay UPI + cards + netbanking + wallets + COD with risk scoring (cap on COD value, COD-deny for repeat no-shows) + refunds (partial: per-item; full: whole order) + signed-webhook handler (raw-body capture pattern) + idempotency table + settlement reconciliation + Razorpay Route for multi-outlet chains (commission split: outlet 92% / chain HQ 8% configurable) + tip routing to assigned waiter (if waiter ID captured at order) + tab-mode for dine-in (multiple orders accumulated, paid at end)."
    status: pending
  - id: p13
    content: "Phase 13: services/promotions-service module — coupons (flat / percent / BOGO / free-delivery / first-order) + happy-hours (time-windowed % off on configurable categories) + festival-offers (Diwali/Christmas/local-festival auto-detection via cal lookup) + loyalty points (earn-per-rupee + redemption + tier-based multiplier) + referral codes (give X / get Y) + auto-replenish subscriptions (weekly tiffin delivery for office lunch). Razorpay Subscriptions API where recurring."
    status: pending
  - id: p14
    content: "Phase 14: services/notification-service module — email via Resend + SMS via MSG91 + WhatsApp Cloud via Meta Business API + in-app push via Expo Notifications + outbox-event consumer. Templates: order-confirmation, KOT-acknowledged, item-ready, ready-for-pickup, delivery-out, delivery-delayed, payment-receipt, reservation-confirmation, reservation-reminder, no-show-notification, coupon-issued, loyalty-tier-up. WhatsApp 24h-window enforcement: use approved templates for business-initiated, free-form for user-initiated within 24h."
    status: pending
  - id: p15
    content: "Phase 15: services/tax-service module — GST computation per order (5% for non-AC restaurants <Rs 7.5L revenue; 18% for AC + ITC eligible; 12% for chains >Rs 7.5L without ITC) + per-outlet GST registration tracking + service-charge handling (mandatory disclosure as 'optional' per 2022 CCPA guideline) + GST invoice PDFs with QR + e-invoicing for B2B catering orders (corporate clients with GSTIN, mandatory for >Rs 5cr-turnover restaurants per 2023 IRP rules)."
    status: pending
  - id: p16
    content: "Phase 16: apps/web-diner (Next.js 16 + Radix + CSS Modules + TanStack Query + Workbox PWA). Design Discovery FIRST per page family (QR-landing showing outlet + table info, menu with sticky category nav + filters dietary/spice/price/avg-prep-time, item-detail with variants + modifiers + add-ons, cart with split-bill option for dine-in, checkout with Razorpay + UPI deeplink, order-tracking with KDS-stage indicators, optional reservation pre-booking, optional account creation for loyalty). PWA install prompt + offline-cart-resume (poor-signal-tolerant)."
    status: pending
  - id: p17
    content: "Phase 17: apps/web-admin (Next.js 16). Design Discovery FIRST (owner login, outlet selector for chains, today-dashboard with live order feed + revenue ticker, menu CRUD with bulk-import CSV, ingredient master, low-stock alerts, KDS-monitor mirror, reservation calendar, waitlist queue, promotions manager, staff invites with RBAC, payouts ledger, GST reports, insights charts). Mobile-responsive but desktop-first."
    status: pending
  - id: p18
    content: "Phase 18: apps/mobile-kitchen (Expo + Expo Router + React Native, tablet-optimized landscape). Design Discovery FIRST. Sticky KDS grid one card per active item, large fonts (90+ users), bump-bar gesture (swipe to mark READY), audio chime on NEW order, station filter, manager-override unlock for refire/cancel, offline-first via SQLite mirror (kitchen tablets in basement of restaurants often lose wifi). Expo Notifications for cross-station handoffs. EAS Build to App Store + Play Store; sideload APK for outlet-issued Android tablets."
    status: pending
  - id: p19
    content: "Phase 19: apps/mobile-staff (Expo + Expo Router, phone-first portrait). Design Discovery FIRST. Role-based UI: waiter mode (table picker → menu → modifiers → submit; queue management; bill-print), manager mode (today dashboard, void-item with reason, comp meals, staff break tracking), owner mode (revenue dashboard, alerts, switch-outlet). Biometric login. Offline-first for waiter taking orders in basements."
    status: pending
  - id: p20
    content: "Phase 20: services/review-service + services/integration-service + services/insights-service modules. Review: post-meal feedback via WhatsApp link, photo upload to R2, complaint-resolution workflow with manager escalation, sentiment analysis batched nightly. Integration: inbound Petpooja webhook (for restaurants already on Petpooja switching gradually), Zomato/Swiggy order import (for chains running aggregator + dine-in side-by-side). Insights: peak-hour heatmap, item-popularity rolling 30-day, footfall forecast 7-day ahead, anomaly-detection (sudden item cancellation rate spike alerts)."
    status: pending
  - id: p21
    content: "Phase 21: observability hardening — Grafana Cloud dashboards (kitchen-SLA by station, payment-success by gateway, RFC9457 errors by service, free-tier burn) + alert rules (KOT-printer-offline >5min, payment-failure-rate >2%, order-route-to-kitchen-latency p99 >3s, Atlas connection pool exhaustion) + Loki queries + Tempo trace correlation + RUM via PostHog + 5 runbooks (kitchen-printer-fallback.md, payment-gateway-outage.md, atlas-connection-storm.md, expo-eas-build-failure.md, oracle-vm-reclaimed-by-idle-policy.md)."
    status: pending
  - id: p22
    content: "Phase 22: launch — execute docs/runbooks/going-to-production.md checklist. Vercel Hobby → Pro for 2 web apps (commercial-use compliance). Razorpay live. Petpooja Sandbox → Live (if used). Smoke load test 100 concurrent orders. OWASP ASVS L2 self-audit. SBOM via dependency-cruiser. DR drill (Atlas point-in-time restore + R2 redo). Pilot outlet onboarding: 1 single-outlet, 1 small-chain (3 outlets). 30-day post-launch SLO review."
    status: pending
isProject: false
---

# Restaurant Ordering Platform — Architecture & Phase Plan

## 1. Recommendation (TL;DR)

A greenfield production-grade restaurant ordering platform on the **same modular-monolith template as LotusGift v2**, adapted for restaurant-domain invariants: QR-menu dine-in flow + multi-channel order fan-out + station-routed kitchen-display + table reservations + multi-outlet chain support + India-specific GST and service-charge rules.

**Why this template wins for restaurants**: The L0–L6 layer model, transport-agnostic outbox, Zod-first API contracts, tier-gated test coverage, free-tier-first hosting (Oracle Always Free + Vercel Hobby + MongoDB Atlas M0 + Cloudflare R2 + Upstash Redis + PostHog), and CLI-only scaffolding are all directly applicable. The corporate-gifting deltas (RFQ, customization, recipient-list) are removed and replaced with restaurant-specific deltas (kitchen-station routing, reservation deposits, ingredient BOM, multi-outlet table layouts).

**Stack verified 2026-05-13**: Next.js **16.2.6** + NestJS **11** + nestjs-zod **5.3** + Mongoose **9.6.1** + Better-Auth ≥1.5 + `@thallesp/nestjs-better-auth` **2.6** + Kubb **3** with `@kubb/plugin-react-query` + Atlas M0 (3 search indexes / <2M docs / <10GB) + Oracle Always Free A1.Flex 4 OCPU/24 GB ARM (Mumbai) + Vercel Hobby (1M function invocations + 4 active-CPU-hours + 5K image transformations included) + Cloudflare R2 (10 GB-month + 1M Class-A + 10M Class-B + **free egress**) + Upstash Redis Free (256MB + 500K commands/month) + Razorpay (UPI + cards + Route) + WhatsApp Cloud API (Meta) + Expo (latest SDK via `create-expo-app@latest`).

## 2. Domain summary

**Who the platform serves**:
- **Diners** scan QR at table → web-diner PWA → browse menu → add to cart → pay UPI → track to-ready in real time. Anonymous-OK; account optional for loyalty.
- **Restaurant owners** (single outlet or chain) → web-admin → manage menu + ingredients + reservations + promotions + revenue + staff invites + multi-outlet rollup.
- **Kitchen staff** → tablet-mounted mobile-kitchen Expo app → station-filtered KDS → bump-bar workflow → audio alerts on new orders.
- **Front-of-house staff** (waiters + managers) → mobile-staff Expo phone app → role-based: take walk-in orders, manage tables, void/comp, manager dashboard.

**One-line "job to be done"**:
- Diner: "Order the right food fast without flagging down a waiter."
- Owner: "Replace ₹3-7k/month per outlet of POS subscriptions with a free-tier-hosted system I own."
- Kitchen: "See incoming tickets at a glance + know what's late."
- Waiter: "Take orders without paper notepads and without the POS terminal queue."

**Success metrics**:
- Diner: time-from-QR-scan-to-order-placed < 4min (median); abandon-rate < 12%.
- Kitchen: avg-item-prep-time hit-rate vs menu-set target ≥ 75%; KDS-NEW-to-ACK latency p99 < 60s.
- Order: payment-success-rate ≥ 98%; refund-rate < 1.5%.
- Reservation: no-show-rate < 8% (deposit-protected ones), < 18% (deposit-free).
- Owner: monthly software cost <₹500 per outlet (vs Petpooja base ₹3,000/mo + per-feature add-ons).

## 3. Target architecture

```mermaid
flowchart TB
  subgraph Vercel [Vercel - 2 Next.js apps + Expo EAS]
    WD[web-diner PWA]
    WA[web-admin]
    EAS[Expo EAS Build/Update]
    MK[mobile-kitchen iOS+Android]
    MS[mobile-staff iOS+Android]
  end

  subgraph Oracle [Oracle Cloud Always Free Mumbai]
    NGINX[nginx + Let's Encrypt]
    GW[apps/api-gateway<br/>NestJS modular monolith]
    NGINX --> GW
    GW --> AUTH[auth-service]
    GW --> OUT[outlet-service]
    GW --> MENU[menu-service + Atlas Search]
    GW --> INV[inventory-service]
    GW --> ORD[order-service]
    GW --> KIT[kitchen-service]
    GW --> RES[reservation-service]
    GW --> PAY[payment-service]
    GW --> PROMO[promotions-service]
    GW --> NOTIF[notification-service]
    GW --> TAX[tax-service]
    GW --> REV[review-service]
    GW --> INT[integration-service]
    GW --> INS[insights-service]
  end

  Bus[OutboxPort<br/>in-process EventEmitter MVP]
  AUTH -. events .-> Bus
  OUT -. events .-> Bus
  MENU -. events .-> Bus
  INV -. events .-> Bus
  ORD -. events .-> Bus
  KIT -. events .-> Bus
  RES -. events .-> Bus
  PAY -. events .-> Bus
  Bus -. events .-> NOTIF
  Bus -. events .-> INS

  WD --> CF[Cloudflare DNS + CDN]
  WA --> CF
  MK --> CF
  MS --> CF
  CF --> NGINX

  MONGO[(MongoDB Atlas M0 AWS Mumbai<br/>collection-namespaced + Atlas Search)]
  REDIS[(Upstash Redis Mumbai)]
  R2[(Cloudflare R2<br/>menu images + receipts + review photos)]
  RZP[Razorpay + Route]
  WA_CLOUD[WhatsApp Cloud API + MSG91 SMS + Resend Email]
  KOT_PRINTER[ESC/POS thermal printer per outlet]
  IRP[GST IRP e-invoice for B2B catering]
  PETPOOJA[Petpooja / DotPe / Zomato / Swiggy webhooks]

  GW --> MONGO
  GW --> REDIS
  MENU --> R2
  REV --> R2
  PAY --> RZP
  NOTIF --> WA_CLOUD
  KIT --> KOT_PRINTER
  TAX --> IRP
  INT --> PETPOOJA

  SENTRY[Sentry]
  GRAFANA[Grafana Cloud]
  POSTHOG[PostHog Cloud EU]
  GW -. errors .-> SENTRY
  GW -. logs+traces .-> GRAFANA
  GW -. server events .-> POSTHOG
```

## 4. Service-by-service breakdown

### 4.1 auth-service
Better-Auth + `@better-auth/mongo-adapter` + 3 org types:
- `outlet-org` — single-outlet or chain HQ; KYC (GSTIN + PAN + bank) + admin approval gate before activation.
- `staff-org` — internal employees of an outlet-org with roles: `owner` / `manager` / `cashier` / `waiter` / `cook` / `kitchen-display-only`.
- `customer-org` — optional, for loyalty-program members; allows recipe favourites, address book, reservation history.

Plus anonymous QR-diner sessions (no org required) — keyed by `(outletId, tableId, deviceId)` cookie for cart continuity within a single visit.

Passkey/WebAuthn mandatory for owner; optional below. 2FA TOTP mandatory for owner+manager; optional below. Phone OTP via MSG91 for all diner login flows (no email-password for diners — friction kills conversion).

### 4.2 outlet-service
Multi-outlet registry. Each outlet has:
- Geocoded address + city + pincode + lat/lng (for "nearest outlet" routing in chain apps).
- Operating hours per weekday (with break support: 11am-3pm + 6pm-11pm for many Indian restaurants).
- Cuisine tags + dietary capability (pure-veg, no-egg, jain-meals-available, halal-certified).
- Table layout editor (zones: indoor / outdoor / private-room / counter; tables with seat-count and QR-code-URL auto-generated; one QR per table).
- Outlet-level settings: service-charge optional (must default OFF post-2022 CCPA), tip-suggestion %, languages enabled, currencies, GST registration #.
- Staff-to-outlet assignment (manyToMany via `staff-org` membership).
- Per-outlet SLA scorecard for chains (avg-prep-time vs target, payment-success, no-show-rate).

### 4.3 menu-service
- Taxonomy: `category` (Starters/Mains/Desserts/Beverages) + `subcategory` (Indo-Chinese/South/North/Continental) + `cuisine` + `dietary` (veg, non-veg, jain, vegan, gluten-free, halal, kosher) + `spice-level` (mild/medium/spicy/very-spicy) + `prep-time-minutes`.
- Variants: size (regular/half/large), sweetness (sugar-free/low/regular), oil-level (less/regular/extra).
- Modifiers (add-ons with price deltas): extra cheese ₹40, no onion (₹0), less spicy (₹0), gluten-free crust (+₹80).
- Availability schedules: lunch-only items, weekend specials, festival menus auto-publish/depublish by date.
- Multi-language: item names + descriptions in English + Hindi + 1-2 regional (per outlet language setting).
- Images: Cloudflare R2 with auto-WebP + responsive variants.
- Atlas Search: facets on `category` + `dietary` + `cuisine` + `priceBand` + `spice-level`; autocomplete on `name` + fuzzy.

### 4.4 inventory-service
- Ingredient master (per-outlet, because supplier and price differ): `chicken-boneless-curry-cut`, unit `kg`.
- Conversions: `1 chicken-curry-portion` = `0.25 kg chicken + 0.05 kg onion + 0.03 kg tomato + 0.005 kg garam-masala + 0.02 L oil`.
- Recipe BOM joins menu-item → N ingredients with quantities.
- Per-outlet stock ledger updated on each `order.placed` via BOM lookup → ingredient deductions in same Mongo transaction.
- Low-stock alerts: BOM-projected depletion based on rolling-7-day avg consumption — alert when projected runout < 36h.
- Dead-stock + expiry tracking for perishables (dairy, leafy greens, prepped sauces).
- Waste log: spoilage / spillage / staff-meal counted out of inventory with reason codes.
- Audit trail on every adjustment with `staffId` + `reason` + `timestamp`.

### 4.5 order-service
Multi-channel order model. `Order` has:
- `channel`: `dine-in` | `takeaway` | `delivery` | `room-service` | `aggregator-zomato` | `aggregator-swiggy` | `aggregator-other`.
- Channel-specific fields: `tableId + dinersCount` (dine-in), `pickupTime` (takeaway), `deliveryAddress + deliverySlot + riderId?` (delivery), `roomNumber` (room-service), `externalOrderId + commissionPct` (aggregator).
- Line items reference `menuItemId + variantId + modifiers[] + qty + specialInstructions`.
- Saga orchestrator:
  1. Validate inventory availability via BOM.
  2. Reserve ingredients (decrement stock ledger).
  3. Fan out KOT to kitchen-service per `item.station` (cold / hot / bar / dessert / tandoor).
  4. Authorise payment (for takeaway/delivery/room-service; dine-in pays at end via tab).
  5. Compensation paths: payment-fail → release reservations + alert diner with "retry payment"; KOT-printer-offline → manager-approved manual workflow + audit log entry.

### 4.6 kitchen-service
- KDS state machine per item: `NEW` → `ACK` → `PREPARING` → `READY` → `SERVED` (or `CANCELLED` via manager override).
- Per-station fan-out: an order with starters (cold) + mains (hot) + dessert (dessert station) fans into 3 KOTs; each station's tablet sees only its own.
- Bump-bar shortcuts: swipe-right to ACK; swipe-up to READY; long-press for refire.
- Audio alerts on `NEW` (configurable chime per station).
- SLA tracking: item exceeds menu's `prep-time-minutes` turns red.
- ESC/POS thermal-printer integration via WebUSB (web-admin print server) or LAN-printer (kitchen-tablet print agent).
- Cloud-printable mode for outlets without a local print agent (server-side render PDF, dispatch via Cloud Print API of choice).
- Per-station performance dashboard: avg-time-to-ready, on-time-%, refire-count, top-late-items.

### 4.7 reservation-service
- Bookings: `outletId + zoneId? + tableId? + date + time + partySize + customerName + customerPhone + email? + specialRequests`.
- Availability query: joins to outlet-service table layout + existing bookings (with buffer time per outlet).
- Optional deposit: configurable per-outlet; collected via Razorpay; refunded on show, captured on no-show.
- Waitlist for popular slots; notify-on-availability.
- Auto-confirmation via WhatsApp template.
- Reminders T-24h + T-2h via WhatsApp.
- No-show grace period (default 15min, configurable per outlet).
- Walk-in capture (front-of-house records walk-in as a "reservation now" for analytics parity).
- Table-turnover analytics (avg seating duration per zone, time-of-day, day-of-week).

### 4.8 payment-service
- Razorpay UPI + cards + netbanking + wallets + COD.
- COD risk scoring: cap on COD order value (configurable), block COD for repeat no-shows (auto-flag after 2 no-shows in 30 days).
- Refunds: partial (per-item with restock-or-waste flag) and full.
- Signed webhook handler — raw-body capture pattern (same as LotusGift v2's [apps/api/src/main.ts](https://github.com/goldr0g3r/lotusgift) pattern at PR-1).
- Idempotency table keyed by `razorpayPaymentId`.
- Settlement reconciliation: nightly cron pulls Razorpay settlement report, marks orders SETTLED.
- Razorpay Route for multi-outlet chains: configurable split (outlet 92% / chain HQ 8% / waiter-tips routed to waiter's payout account if linked).
- Tab-mode for dine-in: line items accumulate against a `tableSession`, paid at end of meal with optional split-by-person.

### 4.9 promotions-service
- Coupons: `flat ₹X off` / `percent X% off cap ₹Y` / `BOGO on category Z` / `free-delivery` / `first-order` / `referral` (give X / get Y).
- Happy-hours: time-windowed % off on configurable categories (e.g., 4-7pm 20% off Starters).
- Festival offers: cron-driven auto-apply on Diwali / Christmas / Holi / Eid / outlet-configured local-festival dates.
- Loyalty points: configurable earn-per-rupee + redemption rate; tier-based multiplier (Silver 1x / Gold 1.5x / Platinum 2x).
- Auto-replenish subscriptions: weekly tiffin delivery for office lunch (Razorpay Subscriptions API).
- Promotion analytics: redemption rate, GMV uplift, cannibalisation (did 20%-off-Starters reduce paid-Starters orders?).

### 4.10 notification-service
- Channels: Resend (email) + MSG91 (SMS) + WhatsApp Cloud (Meta Business API) + Expo Push Notifications (mobile).
- Templates: order-confirmation, KOT-acknowledged, item-ready (per-item), ready-for-pickup (full order), delivery-out, delivery-delayed, payment-receipt, reservation-confirmation, reservation-reminder, no-show-notification, coupon-issued, loyalty-tier-up.
- WhatsApp 24h-window enforcement: approved templates for business-initiated (proactive); free-form OK only within 24h of user-initiated message.
- WhatsApp BSP: Meta Cloud direct (no per-conversation BSP fees beyond Meta's session pricing) — fallback to MSG91 if Meta unavailable.
- Per-outlet template approvals (chains may want HQ-controlled templates).

### 4.11 tax-service
- GST calculation:
  - `5%` for non-AC restaurants <Rs 7.5L annual revenue (no ITC).
  - `5%` for AC restaurants <Rs 7.5L annual revenue (no ITC).
  - `18%` for AC restaurants in 5-star hotels or food courts where ITC is claimed.
  - `12%` for chains >Rs 7.5L annual revenue (no ITC, 2024 GST council update — verify before launch).
- Per-outlet GST registration tracking.
- Service-charge handling: mandatory disclosure as "optional/at-your-discretion" per Department-of-Consumer-Affairs 2022 guideline — UI shows it as opt-in toggle for the diner at checkout.
- GST invoice PDFs with QR code + IRN (Invoice Reference Number for B2B).
- E-invoicing for B2B catering orders: mandatory for restaurants with >Rs 5cr turnover per current IRP rules; auto-detected from outlet annual-revenue field.

### 4.12 review-service
- Post-meal feedback link sent via WhatsApp T+90min after `order.served`.
- 5-star rating + free-text + optional photo upload to R2.
- Complaint workflow: < 3 stars or photo flagged auto-routes to manager queue; SLA 24h for response.
- Sentiment analysis batched nightly via insights-service (PostHog cohort or OpenAI nano model).
- Public review opt-in (Google Reviews / Zomato review integration via deeplink, never auto-posted).

### 4.13 integration-service
- Petpooja inbound: webhook ingests existing Petpooja orders to enable gradual migration.
- DotPe alternative integration (smaller player but better pricing for some).
- Zomato / Swiggy aggregator order import (for chains running aggregator + dine-in side-by-side).
- Outbound: push prep-status to aggregator if their API supports (Swiggy SODA / Zomato Auto-Accept).

### 4.14 insights-service
- Peak-hour heatmap (rolling 30-day).
- Item popularity (rolling 30-day with novelty boost for new items).
- Footfall forecast 7-day ahead (simple seasonal-ARIMA initially; ML-served via posthog cohort exports + light Mongo aggregates).
- Anomaly detection: sudden cancellation-rate spike (>3 std-dev) alerts manager.
- Dynamic pricing recommendations: suggest happy-hours for low-velocity time-slots; suggest premium add-on placement.

## 5. Web + mobile app design language

The visual identity lives in `packages/design-tokens` (TS source-of-truth, emits `tokens.ts` + `tokens.scss` + `tokens.native.ts` + Figma sync JSON) and is consumed by both `@repo/ui` (Radix + CSS Modules + Sass, for Next.js) and `@repo/ui-native` (React Native primitives + tamagui-or-stylesheet-decided-in-research-note, for Expo).

**Tokens (initial palette — refined per Design Discovery)**:
- Colors: appetite-warm greens (`brand.green.500=#1B7A3E`) + accent terracotta (`brand.terracotta.500=#D9542B`) + cream backgrounds (`brand.cream.50=#FFF8EE`) + ink (`brand.ink.900=#1A1A1A`).
- Typography: Inter (sans) + Fraunces (display, food-evocative serif) — both via `next/font/google` and Expo Font.
- Radius: 4xl=2rem for hero cards; sm=0.375rem for buttons.
- Shadow: `panel`, `pill`, `soft`, `elevated`, `glow-cta`.
- Animation: `fade-in-up`, `slide-down`, `chime-pulse` (for new-order KDS alert), `shimmer` (skeleton).
- Sass mixins for web: `btn-primary` (terracotta), `btn-ghost`, `eyebrow`, `h1-display`, `chip`, `price-tag`.

WCAG 2.2 AA floor + `@axe-core/playwright` in CI gates every web page.

Mobile a11y via `@testing-library/react-native` + manual VoiceOver/TalkBack pass per page-family.

## 6. Phased plan (22 phases)

P0 lays foundation. P1–P3b are leaf packages. P4 is the gateway shell. P5–P15 are services (one phase each). P16–P19 are the 2 web + 2 mobile apps (Design Discovery first per page family). P20–P22 close out. Every phase: research-note → epic → PRs → tests → phase-acceptance, identical to LotusGift v2 workflow.

## 7. Sub-plan + status-sync workflow (per todo)

Same as LotusGift v2 — every Phase-0..Phase-22 todo follows:

1. **Draft sub-plan** in `.cursor/plans/<todo-id>_*.plan.md` with research summary, retrieval-dated URLs (≤14 days), file-by-file deliverables, acceptance criteria, open questions.
2. **Deep research** — `WebFetch` / `WebSearch` latest official docs for every dependency the todo touches; bake citations into `docs/research/phase-<N>-<topic>.md`.
3. **User review** of the sub-plan.
4. **Execute** (agent mode) — CLI-only for scaffolding.
5. **Status sync**: update parent plan todo status; update GitHub Projects v2 item; update linked issue + close on PR merge; link PR into research note.
6. **Loop back to plan mode** for next todo.

NO step is skipped, even for small todos.

## 8. First-wave deliverables (Phase 0, 8 PRs — reordered: archive+scaffold FIRST)

- **PR-1 `chore(scaffold)`**: `pnpm dlx create-turbo@latest --example with-nestjs --package-manager pnpm` (sibling temp dir + move). Rename root `apps/api` → `apps/api-gateway`. Add 2 Next.js apps + 2 Expo apps via CLI. Generate 14 empty Nest libraries + empty packages via scaffold script. CLI captures latest stable versions.
- **PR-2 `chore(rules)`**: 14 base rules + restaurant-specific `restaurant-domain.mdc` (KOT routing, order-state-machine, kitchen-station fan-out, reservation no-show, multi-outlet collection-namespacing) + Copilot mirrors + 4 base subagents + 1 new `restaurant-domain-auditor`. (Completed at scaffold time — this PR is the codified commit.)
- **PR-3 `docs(architecture)`**: README + dep-graph SVG + ADR-001..ADR-008.
- **PR-4 `ci`**: full workflow surface + `restaurant-domain.yml` linter (asserts order-state-machine completeness, KOT routing coverage on menu-item changes).
- **PR-5 `feat(infra)`**: `docker-compose.yml` for local dev (Mongo + Redis + Mailpit + OTEL collector + ESC/POS emulator).
- **PR-6 `docs(design)+feat(design-tokens)+feat(ui)+feat(ui-native)`**: design system source-of-truth + tokens + `@repo/ui` + `@repo/ui-native` baselines.
- **PR-7 `docs(runbook)+infra(oracle)`**: Oracle deploy runbook + nginx + Certbot + UFW + fail2ban + heartbeat-ping cron every 6h.
- **PR-8 `docs(runbook)`**: going-to-production + scaling-up + free-tier-burn + incident-response + backup-restore + oracle-quarterly-review + **kds-printer-fallback** (restaurant-specific).

Plus, alongside via gh CLI + GitHub MCP: 23 milestones + label set + Phase-0 Research-Note + Epic + Phase-Acceptance issues + CODEOWNERS + branch protection on main. PAUSE before opening P1+ issues for user review.

## 9. Hosting + free-tier strategy

- **Backend**: Oracle Cloud Always Free Mumbai A1.Flex (4 OCPU + 24 GB RAM ARM, confirmed 2026-05-12). Single VM runs `apps/api-gateway` Node process (modular monolith) + nginx + Certbot. Heartbeat-ping cron every 6h mitigates the 7-day 95th-percentile-<20% idle reclaim policy.
- **Web frontend**: Vercel Hobby (4 Active CPU-hours + 360 GB-hrs Provisioned Memory + 1M invocations + 5K image transformations + 50K analytics events included monthly per [Vercel pricing 2026-05-13](https://vercel.com/docs/pricing)) for dev preview → Vercel Pro at P22 launch (commercial-use compliance). 2 separate Next.js projects each bound to a subdomain.
- **Mobile frontend**: Expo EAS Build (free tier sufficient for solo + early-stage; Production tier required for organisation-level CI builds — revisit at P22). Apps published to App Store + Play Store; APK sideload supported for outlet-issued Android tablets.
- **Data**: MongoDB Atlas M0 (AWS Mumbai) — collection-namespaced per service module to fit the "1 cluster per project" limit. **Atlas Search budget: 3 indexes total** — allocated to `menu.items` (catalog search), `outlet.outlets` (chain directory), and `order.orders` (admin lookup). All other search via standard Mongo queries.
- **Cache + sessions + idempotency**: Upstash Redis Free Mumbai — **256MB data + 500K commands/month** (per [Upstash pricing 2026-05-13](https://upstash.com/pricing)). Cache TTLs tuned to fit the 500K-cmd ceiling: menu reads cached 5min; payment-idempotency keys 24h.
- **Objects** (menu images + receipts + review photos): Cloudflare R2 — **10 GB-month + 1M Class-A + 10M Class-B + free egress** (per [R2 pricing 2026-05-13](https://developers.cloudflare.com/r2/pricing/)). WebP-optimised, served via Cloudflare CDN.
- **Email / SMS / WhatsApp**: Resend (email) + MSG91 (SMS) + WhatsApp Cloud direct (Meta).
- **Observability**: Sentry (errors + replay) + Grafana Cloud (logs/traces/metrics 14-day retention) + PostHog Cloud EU (product analytics + feature flags + session replay).
- **Payments**: Razorpay live for card/UPI/netbanking/wallets; Razorpay Route for multi-outlet split; Razorpay Subscriptions for auto-replenish tiffin.
- **Source control + PM**: GitHub repo `goldr0g3r/restaurant-ordering` (PUBLIC) + Issues + Milestones + Labels + Projects v2.

70%-of-quota threshold opens an upgrade-path research-note via weekly cron (`scripts/free-tier-quota-burn.ts`).

## 9b. GitHub tooling strategy

- **GitHub MCP server** (`user-github`) handles: `issue_write`, `pull_request_*`, `push_files`, `create_branch`, `create_or_update_file`, `delete_file`, `get_file_contents`, `search_*`, `list_*`, `request_copilot_review`, `assign_copilot_to_issue`, `merge_pull_request`.
- **`gh` CLI** fills the MCP gaps: `gh label create`, `gh api repos/.../milestones`, `gh api repos/.../branches/main/protection`, `gh project create/edit/field-create` (Projects v2 GraphQL), `gh ruleset`.
- **Direct REST/GraphQL via `Invoke-RestMethod`** is a fallback only.
- **PAT scopes** documented in `docs/runbooks/github-setup.md`.

## 10. Open questions (parked for relevant phase research notes)

- **P5**: Diner OTP rate-limit policy — per-phone, per-device, per-IP? Recommend: 3 OTP/15min per-phone, 10/hour per-IP, 5/15min per-device, all enforced via Upstash Redis sorted-set.
- **P6**: QR-code-per-table generation — static (printed once) or rotating (refreshed nightly for security)? Recommend: static with table-id binding; rate-limit at server side; revoke + reprint on theft report.
- **P7**: Atlas Search budget — allocate the 3rd index to `order.orders` or `review.reviews`? Recommend: `order.orders` for admin lookup; reviews use standard Mongo + Mongoose text index.
- **P7**: Menu multi-language — auto-translate via DeepL/Google or owner-supplied? Recommend: owner-supplied for accuracy; provide DeepL-suggest button to reduce friction.
- **P8**: Recipe BOM authoring UX — table-editor or visual designer? Recommend: table-editor MVP with bulk-CSV import.
- **P9**: Auto-routing thresholds — what defines an "out-of-stock" rejection vs a "delay-and-notify" path? Recommend: ingredient-shortage <50% of order → delay-and-notify; >50% → reject.
- **P10**: KDS UX — bump-bar vs touch-tap? Recommend: both supported, bump-bar default on tablet; touch-tap fallback.
- **P10**: ESC/POS thermal-printer library — `escpos` (npm, 14yo) vs `node-thermal-printer` (npm, actively maintained) vs custom? Recommend: `node-thermal-printer` based on P10 research note.
- **P11**: Reservation deposit refund window — 24h cancellation free, post-24h cancel forfeits? Recommend: outlet-configurable with platform-default 24h.
- **P12**: COD risk-scoring source — internal repeat-no-show signal only, or integrate external (e.g., RazorpayX)? Recommend: internal only for MVP, external in Phase-2.
- **P13**: Loyalty program — outlet-scoped or chain-scoped (cross-outlet points)? Recommend: chain-scoped with outlet-override.
- **P14**: WhatsApp templates — owner-customisable or platform-standardised? Recommend: platform-standardised v1 with owner-override at chain-org level.
- **P15**: Service-charge default — show toggled-off at checkout (compliance-safe) or toggled-on (revenue-friendly)? Recommend: toggled-off by default per 2022 CCPA guideline.
- **P16**: PWA offline-cart — required for poor-signal outlets? Recommend: yes, Workbox-based cache + IndexedDB cart, sync on reconnect.
- **P18/P19**: Expo managed vs bare workflow — managed sufficient or do we need bare for native print-driver integration on kitchen-tablet? Recommend: managed for MVP, bare evaluated at P21 if print-driver pains emerge.
- **Tooling**: GitHub Issues vs Linear — pick before P0 issue seeding. Recommend: GitHub Issues (free, integrated with Projects v2 + Actions).
- **Scaling**: Trigger thresholds for `order` / `kitchen` microservice split — orders/day per outlet × outlets-on-platform; revisit at GMV ₹50 lakh/month.

---

**Status**: Phase 0 scaffolding complete (this plan + rules + agents + AGENTS.md + CLAUDE.md + README + .gitignore + copilot-instructions). Phase-0 research note `docs/research/phase-0-rules.md` authored with retrieval-dated citations. All other phase deliverables PENDING — research-note-driven implementation begins at PR-3.

**Last validated**: 2026-05-13. Next dependency re-verification deadline: 2026-05-27 (per `always-latest-docs.mdc` 14-day rule).
