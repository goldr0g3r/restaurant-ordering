# AGENTS.md — Restaurant Ordering Platform

This file is the entry point for **non-Copilot AI coding agents** (Cursor agents, Claude Code, OpenAI Codex, Aider, Cline, Continue, etc.) working on this repo. It follows the [agentsmd.net](https://agentsmd.net) nearest-wins lookup convention.

## Project

QR-code menu + dine-in / takeaway ordering + table reservation + kitchen-display platform for single-outlet and small-chain restaurants. India-first deployment on free-tier infrastructure (Oracle Cloud Always Free + Vercel Hobby + MongoDB Atlas M0 + Razorpay + Cloudflare R2 + Upstash Redis). Web (Next.js) for diners + owner dashboard; Expo (React Native) mobile apps for kitchen display, waiter ordering, and owner-on-the-go management.

Architecture is a modular monolith of Nest libraries mounted by a single `apps/api-gateway` process (same template as the LotusGift v2 reference build).

## Read these in order

1. **Project overview, architecture, build commands, validation steps** → `.github/copilot-instructions.md` (mirrors this file's content for Copilot's loader).
2. **Path-specific rules** → `.cursor/rules/` (Cursor format). Each rule has `globs:` frontmatter; agents auto-apply.
3. **Parent plan** → `.cursor/plans/restaurant_ordering_architecture_*.plan.md` for the phase roadmap and architectural rationale.
4. **Research notes** → `docs/research/` — every dependency choice has a retrieval-dated citation here (per `always-latest-docs` rule).

## Rule index

| Rule | Scope | Always-apply? |
|------|-------|---------------|
| [always-latest-docs](.cursor/rules/always-latest-docs.mdc) | repo-wide | yes |
| [analytics-instrumentation](.cursor/rules/analytics-instrumentation.mdc) | apps + services | path-scoped |
| [api-type-safety](.cursor/rules/api-type-safety.mdc) | API layer | path-scoped |
| [architecture-layers](.cursor/rules/architecture-layers.mdc) | repo-wide | yes |
| [commit-conventions](.cursor/rules/commit-conventions.mdc) | repo-wide | yes |
| [deployment-mode](.cursor/rules/deployment-mode.mdc) | repo-wide | yes |
| [design-discovery](.cursor/rules/design-discovery.mdc) | frontend + UI | path-scoped |
| [event-driven-discipline](.cursor/rules/event-driven-discipline.mdc) | services + events | path-scoped |
| [free-tier-budget](.cursor/rules/free-tier-budget.mdc) | repo-wide | yes |
| [microservice-boundaries](.cursor/rules/microservice-boundaries.mdc) | services | path-scoped |
| [no-composer-2](.cursor/rules/no-composer-2.mdc) | subagent spawning | yes |
| [research-note-per-module](.cursor/rules/research-note-per-module.mdc) | repo-wide | yes |
| [secrets-and-secrets-handling](.cursor/rules/secrets-and-secrets-handling.mdc) | repo-wide | yes |
| [test-coverage](.cursor/rules/test-coverage.mdc) | repo-wide | yes |

## Subagents available (Cursor)

- [`code-reviewer`](.cursor/agents/code-reviewer.md) — proactive code review after edits.
- [`research-note-validator`](.cursor/agents/research-note-validator.md) — validates research notes against `always-latest-docs` + `research-note-per-module`.
- [`phase-acceptance-validator`](.cursor/agents/phase-acceptance-validator.md) — closes-out a phase via the phase-acceptance issue checklist.

## Hard preferences

- **Never** spawn `Task` subagents with `model: "composer-2-fast"` — see [`no-composer-2`](.cursor/rules/no-composer-2.mdc).
- **Never** import another `services/*` module directly — use outbox events or the gateway client.
- **Never** commit a `.env*` file — see [`secrets-and-secrets-handling`](.cursor/rules/secrets-and-secrets-handling.mdc).
- **Always** open a research note before code in a new package — see [`research-note-per-module`](.cursor/rules/research-note-per-module.mdc).
- **Always** verify dependency docs via WebFetch with retrieval date ≤14 days — see [`always-latest-docs`](.cursor/rules/always-latest-docs.mdc).

If you can read this file, you have everything you need to work productively on this repo.
