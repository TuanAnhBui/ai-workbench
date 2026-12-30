# Enterprise Agentic Workbench — Master Architecture & Capstone Blueprint

This document is the shared technical contract for the 21-day build plan:
- [Day 0: Repo Structure & Environment Setup](REPO_AND_ENV_SETUP.md)
- [Daily Human + Coding Assistant Playbook](AI_WORKFLOW_PLAYBOOK.md)
- [Week 1 (Days 1–7): Core Workbench, Eval Gate, Hybrid RAG & Agent Loop](plan/week-1.md)
- [Week 2 (Days 8–14): Trace Split, Versioning, Scale & Model Gateway](plan/week-2.md)
- [Week 3 (Days 15–21): Concurrency, Docker Sandbox, Durability, Streams & Demo](plan/week-3.md)

---

## 1. Capstone Scenario (Canonical Test Fixture)

To keep all 21 days cohesive—so every day's code and tests build toward one real Day 21 demo—we anchor the entire workbench on one realistic enterprise workflow:

**Scenario: Monthly Expense & Policy Compliance Auditor**
1. **Non-tech user (Finance Ops)** uploads two files in chat:
   - `fixtures/expense_policy_v1.txt` (e.g., max meal \$75, receipt required over \$25, flights >\$800 need VP approval, alcohol non-reimbursable).
   - `fixtures/expenses_jan.csv` (20 rows of employee expenses with intentional policy violations, duplicates, and missing receipts).
2. **Chat & Pack:** The user chats over several turns, refines rules mid-conversation (e.g., changes meal cap to \$80 on turn 4), and clicks **Pack Workflow**. The workbench compiles a versioned `WorkflowSpec` (`DRAFT`), separating deterministic steps (`parse_csv`, `calculate_totals`) from LLM steps (`classify_policy_violations`, `draft_audit_summary`).
3. **Eval Gate:** The system runs deterministic + LLM-judge evals on sample fixtures. Only passing workflows (`schema_errors == 0` and `rubric_score >= 4.0`) can be promoted to `APPROVED`.
4. **Tool Governance & Sandbox:** When a user needs a custom calculation not in the Approved Tool Registry (e.g., `per_diem_currency_converter`), the agent drafts an `UNAPPROVED` Python tool, tests it inside a locked-down Docker sandbox (`--network=none`, `--read-only`, no secrets), and queues it for a **Developer** to review and promote to `APPROVED`.
5. **Repeatable Production Execution:** Next month, the user uploads `fixtures/expenses_feb.csv`, selects the Approved Workflow, watches live step-by-step SSE progress, and gets an audited compliance report—safe against worker crashes, double-clicks, and cross-tenant leaks.

---

## 2. Tech Stack & Unified Platform Integration Strategy

| Layer | Choice | Why |
| :--- | :--- | :--- |
| **Backend Service** | `services/workbench-api/` — Python 3.11+, FastAPI, Pydantic v2, SQLAlchemy 2.0 (async) + Alembic | Clean `workbench_api` package namespace, automatic OpenAPI 3.1 contract (`contracts/openapi.json`), native async SSE, gateway-friendly `/api/v1/workbench/...` prefix + `/healthz`/`/readyz`. |
| **Database** | PostgreSQL 16 (`pgvector/pgvector:pg16` in `infra/docker-compose.yml`) | Single engine for relational control plane, `JSONB` workflow specs, `pgvector` embeddings, and `tsvector` BM25 search. |
| **Cache & Streams** | Redis 7 (`redis:7-alpine`) | Per-tenant rate limiting (Day 13), exact/semantic cache (Day 14), and Redis Streams for real-time events (Day 19)—easily bridged to company Kafka later. |
| **LLM SDK** | `openai` Python SDK (OpenAI-compatible client) | One clean interface configurable via `LLM_BASE_URL`, `LLM_API_KEY`, `LLM_FAST_MODEL`, `LLM_STRONG_MODEL` (works with OpenAI, Gemini OpenAI-compat, or local Ollama). |
| **Sandbox** | Docker CLI / `docker-py` (`python:3.11-slim`) | Hard isolation (`--network=none --read-only --memory=256m --cpus=0.5`, 5s timeout, empty env) for unapproved AI-drafted tools. |
| **Reference Frontend** | `apps/workbench-web/` — **Vite + React + TypeScript + Tailwind** | **Best fit for frontend-team handoff:** zero SSR overhead so coding assistants build UI slices fast, forces a strict HTTP/JSON + SSE + OpenAPI boundary, and gives the dedicated frontend team a working TypeScript reference client. |
| **Testing** | `pytest`, `pytest-asyncio`, `httpx` (`AsyncClient`) | Every day ships with automated integration tests against real Postgres/Redis/Docker + an intentional failure/chaos test. |

---

## 3. Architectural Guardrails & AKS / Enterprise Integration Seams

1. **Docker Compose from Day 0 (`infra/docker-compose.yml`):** Postgres 16 (`pgvector`) and Redis 7 boot on Day 0. You unlock features incrementally (relational tables Day 1 → `pgvector`/`tsvector` Day 6 → Redis rate limit/cache/streams Days 13–19) without throwing away SQLite code.
2. **Pluggable `IdentityProvider` (`auth/provider.py`) from Day 1:** Every request resolves `IdentityContext(tenant_id, user_id, role)` via a single dependency (`AUTH_MODE=header` reads `X-Tenant-Id`, `X-User-Id`, `X-User-Role`; `AUTH_MODE=jwt` swaps in corporate SSO/OIDC later without touching routers).
3. **Strict 4-Layer Separation:** `routers/` (HTTP/SSE) → `services/` (business logic) → `db/models.py` (storage), with API payloads isolated in `schemas/`.
4. **Pluggable Tool Adapters (Internal APIs, MCP & External Web Search):** `ToolDefinition` (Day 10) supports `execution_mode: "python_builtin" | "python_sandbox" | "http_api" | "mcp_tool"` behind a uniform `ToolAdapter` interface, storing only secret *reference names* (never raw secrets in Postgres). Includes an approved `web_search` tool (Day 7) with PII-scrubbed outbound queries (Day 17), while unapproved tools remain strictly `--network=none`.
5. **AKS-Ready Runtime Seams:**
   - **Stateless API + Separate Worker (`workbench-worker`, Day 18):** Same container image, two AKS Deployments (`workbench-api` scaled on HTTP RPS; `workbench-worker` scaled on queue depth via KEDA).
   - **Sandbox Abstraction (`SandboxRunner`, Day 16):** `DockerSandboxRunner` locally → swap to **Azure Container Apps Dynamic Sessions** or ephemeral K8s gVisor/Kata Jobs on AKS (never mount `docker.sock` in AKS pods).
   - **Blob Storage Seam (`BlobStore`, Day 1):** `LocalBlobStore` locally → `AzureBlobStore` on AKS.
6. **Schema-Driven Workflow Pages, Safe `if/else` & Intermediate Human Review:** `WorkflowSpec` (Day 2) includes `slug`, `input_schema`, `output_schema`, `ui_config` (so the frontend team can render a dedicated `/workflows/:slug` page per Approved Workflow), optional declarative `condition` predicates for safe `if/else` branching, and `human_review` steps that pause/resume cleanly (Day 17).
7. **Multi-Tenancy v1 → v2 RLS Awareness:** v1 enforces `tenant_id NOT NULL` on every domain table + `scoped_select(...)` (Day 12). All DB sessions flow through `db/session.py` (`get_db_session(identity)`), keeping a clean 2-line hook (`SET LOCAL app.current_tenant_id = :tenant_id`) to enable PostgreSQL Row-Level Security (RLS) in v2 without refactoring services.
8. **Deterministic Test Mode for LLMs & Search:** `llm/client.py` (Days 1–13), `llm/gateway.py` (Day 14+), and `web_search` support `LLM_MOCK_MODE=true` for fast, zero-cost, deterministic `pytest` runs, while live runs use your real API keys.

---

## 4. Target Repository Layout (End of Day 21)

See [REPO_AND_ENV_SETUP.md](REPO_AND_ENV_SETUP.md) for the full annotated directory tree, best-practice explanations, and Day 0 setup commands.

```text
ai-workbench/
├── AGENTS.md
├── Makefile
├── .env.example
├── infra/docker-compose.yml
├── contracts/                      # openapi.json, workflow_spec.schema.json, events.schema.json
├── fixtures/                       # Canonical expense policy & CSV test datasets
├── services/workbench-api/
│   ├── pyproject.toml
│   ├── alembic/
│   ├── scripts/                    # check_tool_compat.py (Day 10), export_dataset.py (Day 11)
│   ├── tests/                      # test_day_01.py ... test_day_21_e2e.py
│   └── src/workbench_api/
│       ├── main.py                 # FastAPI app, /healthz, /readyz, /api/v1/workbench
│       ├── config.py               # Pydantic Settings
│       ├── auth/provider.py        # Pluggable IdentityProvider (header MVP -> JWT later)
│       ├── db/                     # base.py, session.py, models.py
│       ├── schemas/                # Pydantic v2 request/response & WorkflowSpec models
│       ├── middleware/             # request_id.py, latency.py, rate_limit.py
│       ├── llm/                    # client.py, gateway.py, guardrails.py
│       ├── tools/                  # Built-in Approved Tools
│       ├── services/               # chat, packer, evals, rag, executor, traces, tool_registry,
│       │                           # idempotency, sandbox, retry, events, audit, candidates, dataset_export
│       └── routers/                # chat, workflows, runs, tools, rag, metrics, admin, audit
├── apps/workbench-web/             # Vite + React + TS reference client
│   └── src/
│       ├── api/client.ts           # Typed FastAPI client + SSE helper
│       └── pages/                  # WorkbenchChat, WorkflowRunner, ToolReview, AdminMetrics
└── docs/
    ├── ARCHITECTURE.md
    ├── REPO_AND_ENV_SETUP.md
    ├── AI_WORKFLOW_PLAYBOOK.md
    ├── LEARNING_LOG.md
    ├── RFC_AI_WORKBENCH.md
    ├── daily-specs/
    └── plan/{week-1.md, week-2.md, week-3.md}
```

---

## 5. Daily Operating Rhythm (2 Hours / Day)

1. **Morning (15–20 min):** Watch the video in the YouTube companion list, then listen to the day's EPUB chapter + drill.
2. **Architect (15 min, no AI):** Read today's section in `docs/plan/week-X.md` and write `docs/daily-specs/day-XX.md`.
3. **Build (60 min, with coding assistant):** Use Template 2 from [AI_WORKFLOW_PLAYBOOK.md](AI_WORKFLOW_PLAYBOOK.md) — plan first, implement exact files, run `make test`.
4. **Break & Verify (45 min):** Run today's intentional **Failure / Verification Test**, inspect Postgres/Redis directly, and log 3 bullets in `docs/LEARNING_LOG.md`.
