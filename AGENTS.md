# Enterprise Agentic Workbench — Project Rules for Coding Assistants

Read this file before planning or editing code in this repository.

## 1. Project Context & Platform-Ready Architecture
- **Goal:** Build a 21-day MVP of an Enterprise Agentic Workbench pairing *AI Engineering* + *DDIA* principles, structured so it can later integrate cleanly into a **unified company-wide platform**.
- **Master Blueprint:** `docs/ARCHITECTURE.md`
- **Repo & Env Setup:** `docs/REPO_AND_ENV_SETUP.md`
- **Detailed Daily Plans:** `docs/plan/README.md` (tracker), Spec-Driven two-file plans `docs/plan/day-01/{guide.md, agent-tasks.md}` … `day-07/` (Week 1), and `day-08.md` … `day-21.md` (progressively split after Day 7 and Day 14).
- **Reusable Skill Templates:** `templates/skills/workbench-task-runner/SKILL.md` and `templates/skills/workbench-adversarial-review/SKILL.md` (learners copy these into their implementation repo's `.agents/skills/` or `.claude/skills/`, paired with Matt Pocock's `grill-me`, `tdd`, and `improve-codebase-architecture` skills).
- **Backend Service:** `services/workbench-api/` (Python 3.11+, package `workbench_api` under `src/workbench_api/`, FastAPI, Pydantic v2, async SQLAlchemy 2.0, Alembic, PostgreSQL 16 `pgvector` + `tsvector`, Redis 7).
- **Reference Frontend:** `apps/workbench-web/` (Vite + React + TypeScript + Tailwind; thin reference client for future frontend-team handoff; communicates strictly over FastAPI REST + SSE).
- **Contracts:** `contracts/` (`openapi.json`, JSON Schemas, event envelopes).
- **API Prefix:** All domain routes live under `/api/v1/workbench/...`; health probes at `/healthz` and `/readyz`.
- **LLM Client:** OpenAI-compatible Python SDK (`openai`) configured via `LLM_BASE_URL`, `LLM_API_KEY`, `LLM_FAST_MODEL`, `LLM_STRONG_MODEL`, and `LLM_MOCK_MODE`.

## 2. Non-Negotiable Engineering Rules
1. **Plan Before Coding:** For every day's task, present a concise file-by-file plan (schemas, migrations, routes, verification test) before modifying files.
2. **Strict Layering:** Keep `routers/` thin (HTTP/SSE + auth dependency only), put business logic in `services/`, keep Pydantic API models in `schemas/`, and keep SQLAlchemy ORM models in `db/models.py`. Never return raw ORM objects directly from routes.
3. **Pluggable Identity & Tenant Scoping Always:** Extract `(tenant_id, user_id, role)` exclusively via `workbench_api.auth.provider` (`get_identity`). Every domain table includes `tenant_id`. Every DB query, RAG search, and Redis key (`tenant:{tenant_id}:...`) must be strictly scoped by `tenant_id`.
4. **Single LLM Entrypoint:** Never instantiate raw OpenAI clients inside routers or services. Route all LLM calls through `workbench_api/llm/client.py` (Days 1–13) and `workbench_api/llm/gateway.py` (Day 14+).
5. **Immutable Contracts:** Never mutate an `APPROVED` tool version's schema in place; create a new version. Never bypass the Eval Gate when promoting a workflow from `DRAFT` to `APPROVED`.
6. **Real Verification Tests (No Fake Mocks):**
   - `LLM_MOCK_MODE=true` may be used for deterministic, zero-cost LLM responses in `pytest`.
   - **Never** mock away PostgreSQL, `pgvector`, Redis, optimistic locking, fencing tokens, or Docker sandboxing when testing those guarantees. Run against the real `infra/docker-compose.yml` services using the isolated `workbench_test` DB + Redis DB `1` via `make test` and session-scoped `pytest-asyncio` fixtures in `tests/conftest.py`.
7. **Clean OpenAPI Contract:** Use explicit Pydantic request/response models and HTTP status codes (`400`, `401`, `403`, `404`, `409`, `422`, `429`) so `contracts/openapi.json` stays clean for the frontend and platform teams.
8. **Keep Scope Tight:** Implement only the current day's pieces. Do not prematurely build future days' features unless required by `docs/ARCHITECTURE.md`.
9. **Git Hygiene:** After verification passes, summarize exact files changed and test commands run so the user can commit cleanly per day (`day-XX: <summary>`).
