# QAForge Architecture Decisions

## ADR-001: Modular Monorepo Layout
- Single repository keeps application code (`apps/`), polyglot rule/QA services (`services/`), test suites (`tests/`), and documentation (`docs/`) versioned together.

## ADR-002: Database Strategy
- PostgreSQL 16 runs in Docker via `docker-compose.yml` for isolated, reproducible local and CI environments.
- Schema changes use numbered SQL migrations; test data uses idempotent seed scripts.

## ADR-003: Safe Agentic QA (Human-in-the-Loop)
- Workflow: `Requirements → Scenario Generation → Test Case Generation → Human Approval → Approved Test Execution → Result Analysis → Defect Suggestions`.
- AI-generated code is **never** executed automatically. Only pre-existing, reviewed test specs are invoked after explicit human approval.

## ADR-004: Secrets & Configuration
- All secrets and environment-specific settings live in `.env` (gitignored) with `.env.example` as the template.
