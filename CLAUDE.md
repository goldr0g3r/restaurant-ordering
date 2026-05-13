# CLAUDE.md — Restaurant Ordering Platform

This file is the entry point for **Claude Code** (and other Anthropic-based coding agents) working on this repo. It mirrors [`AGENTS.md`](AGENTS.md) so the agentsmd.net nearest-wins lookup picks up either file.

## Read these in order

1. **Project overview + architecture** → [`.github/copilot-instructions.md`](.github/copilot-instructions.md).
2. **Path-specific rules** → [`.cursor/rules/`](.cursor/rules/).
3. **Parent plan** → [`.cursor/plans/restaurant_ordering_architecture_*.plan.md`](.cursor/plans/).
4. **Research notes** → [`docs/research/`](docs/research/).

For the full rule index + subagent list, see [`AGENTS.md`](AGENTS.md). The two files are intentionally synchronized — single content, two filenames.

## Hard preferences

- **Never** spawn subagents with `model: "composer-2-fast"` — see [`.cursor/rules/no-composer-2.mdc`](.cursor/rules/no-composer-2.mdc).
- **Never** import another `services/*` module directly — use outbox events or the gateway client.
- **Never** commit a `.env*` file.
- **Always** open a research note before code in a new package.
- **Always** verify dependency docs via WebFetch with retrieval date ≤14 days.

If you can read this file, you have everything you need to work productively on this repo.
