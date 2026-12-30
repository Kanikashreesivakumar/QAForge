# QAForge — Agentic QA & End-to-End Software Quality Engineering Platform

Enterprise-style Order Management Application paired with a comprehensive multi-language QA automation framework.

## Repository Layout
- `apps/backend` — Node.js + Express + TypeScript REST API (`auth`, `products`, `inventory`, `orders`, `dashboard`, `agentic-qa`)
- `apps/frontend` — React + TypeScript + Vite web client
- `services/py-qa-tools` — Python (`pytest`) data validation & defect analysis helpers
- `services/go-order-rules` — Go (`go test`) pricing, tax, and inventory rule validators
- `tests/e2e` — Playwright + TypeScript (POM, fixtures, specs, utils)
- `tests/api` — Postman collections, environments, Newman CLI scripts
- `tests/db` — PostgreSQL integrity, FK, transaction & API-to-DB validation
- `tests/performance` — k6 smoke, load, stress, spike, and soak tests
- `docs` — Architecture decisions, test plan, RTM, and defect reports
- `.github/workflows` — CI/CD and scheduled/manual performance workflows

## Quick Start (Phase 2+)
1. Copy `.env.example` to `.env` and set local values.
2. Start PostgreSQL: `docker compose up -d postgres`.
3. Follow each phase guide in `docs/`.

## Status
- [x] Phase 1: Architecture & repository setup
- [ ] Phase 2: Application implementation
- [ ] Phase 3: QA documentation & test strategy
- [ ] Phase 4: Unit & Playwright automation
- [ ] Phase 5: API & database testing
- [ ] Phase 6: Performance testing
- [ ] Phase 7: CI/CD integration
- [ ] Phase 8: Defect tracking & debugging
- [ ] Phase 9: Agentic QA integration
- [ ] Phase 10: Final validation & portfolio docs
