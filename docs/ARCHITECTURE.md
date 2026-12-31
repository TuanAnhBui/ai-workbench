# Enterprise Agentic Workbench — Master Architecture & Capstone Blueprint

This document is the shared technical contract for the 21-day build plan:
- **[Interactive Mission Control (Zoomable L0→L1→L2 Architecture + 21-Day Tracker)](../project-management/workbench-dashboard.html)**
- **[Visual Architecture Map (Mermaid Diagrams & Day-by-Day Story)](VISUAL_ARCHITECTURE_MAP.md)**
- [Day 0: Repo Structure & Environment Setup](REPO_AND_ENV_SETUP.md)
- [Daily Human + Coding Assistant Playbook](AI_WORKFLOW_PLAYBOOK.md)
- [21-Day Master Build Tracker & Daily Plans (`day-01.md` … `day-21.md`)](plan/README.md)

---

## 1. Capstone Scenario (Canonical Synthetic Clinical Fixture)

To keep all 21 days cohesive—so every day's code and tests build toward one real Day 21 demo for your first pilot users (**Clinical Specialists**)—we anchor the workbench on a **100% synthetic (zero real PHI)** clinical workflow:

**Scenario: Clinical Specialist Annotation, Guideline & Data Extraction Workbench**
1. **Clinical Specialist (`user`)** authors a workflow via either of two zero-canvas entry points:
   - **Chat-to-Workflow:** Uploads `fixtures/clinical_sop_v1.txt` (synthetic clinical annotation & extraction guideline defining required JSON fields: `diagnosis_code`, `medication`, `dosage_mg`, `adverse_event_flag`, `evidence_quote`, and escalation criteria) + `fixtures/clinical_notes_batch1.csv` (15–20 synthetic de-identified clinical notes), chats over several turns refining edge cases, and packs a `WorkflowSpec` (`DRAFT`).
   - **SOP-to-Workflow (`from-sop`):** Uploads a single SOP/instruction file directly so the agent decomposes it into deterministic + LLM + `human_review` steps and flags `matched_tools` vs. `missing_tools`.
2. **Eval Gate & SME-First Approval (`sme`):** The system runs deterministic checks (JSON schema validity, required fields, unit/range invariants) + LLM-judge faithfulness scoring (`>= 4.0`). A **Lead Clinical SME (`sme`)** reviews the workflow steps and approves the clinical logic first—so developers never waste time reviewing tools for rejected workflows:
   - If all referenced tools are already `APPROVED`, the workflow moves immediately `DRAFT` → **`APPROVED`** (fast-path).
   - If the workflow references any AI-drafted `UNAPPROVED` tool (e.g., `dosage_unit_normalizer` converting `mcg`/`mg`/`g` deterministically), SME approval moves it to **`PENDING_DEV_REVIEW`** and automatically dispatches review requests to developers.
3. **Developer Sandbox Verification & Tool Promotion (`developer`):** A **Developer (`developer`)** tests each queued `UNAPPROVED` tool inside the locked-down Docker sandbox (`--network=none --read-only`, no secrets) and promotes it to `APPROVED`. Once every referenced tool is promoted, the workflow automatically becomes **`APPROVED`**.
4. **Repeatable Governed Execution:** Next batch, a Clinical Specialist opens the workflow's dedicated app view (`/workflows/:slug`), uploads `fixtures/clinical_notes_batch2.csv`, watches live SSE progress, pauses for **`sme` intermediate review** if a severe adverse event is flagged, and exports standardized structured output (`json`/`csv`/`markdown`) with a full clinical chain-of-custody audit trail `(triggering_user, workflow_version, approving_sme, tool_version, approving_developer)`.

> **Local Dev Privacy Rule:** All local fixtures in `fixtures/` MUST be **100% synthetic fake data (zero real patient PHI)**. HIPAA/PHI production hardening (zero-retention Azure OpenAI BAA endpoints, Postgres RLS, SSO, encryption) is documented in the Day 21 RFC.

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
2. **Pluggable `IdentityProvider` (`auth/provider.py`) & 4-Role Governance (`user`, `sme`, `developer`, `admin`):** Every request resolves `IdentityContext(tenant_id, user_id, role)` via a single dependency (`AUTH_MODE=header` reads `X-Tenant-Id`, `X-User-Id`, `X-User-Role`; `AUTH_MODE=jwt` swaps in corporate SSO/OIDC later without touching routers). Approval follows the **SME-First → Dev-Tool-Review** state machine (`DRAFT` → `PENDING_DEV_REVIEW` → `APPROVED`).
3. **Strict 4-Layer Separation:** `routers/` (HTTP/SSE) → `services/` (business logic) → `db/models.py` (storage), with API payloads isolated in `schemas/`.
4. **Pluggable Tool Adapters & SaaS-Aligned Seams:** `ToolDefinition` (Day 10) supports `execution_mode: "python_builtin" | "python_sandbox" | "http_api" | "mcp_tool"` and `scope: "global" | "tenant"` behind a uniform `ToolAdapter` interface, storing only secret *reference names* (never raw secrets in Postgres). Includes an approved `web_search` tool (Day 7) with PII/PHI-scrubbed outbound queries (Day 17), while unapproved tools remain strictly `--network=none`. Day 13 drives rate limits & usage metering from a lightweight `TenantPlan` config (`starter | pro | enterprise`)—no billing code in v1, 100% ready for SaaS v2.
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
    ├── RFC_AI_WORKBENCH.md
    └── plan/{README.md, day-01/{guide.md,agent-tasks.md} ... day-21.md}
```

---

## 5. Daily Operating Rhythm (2 Hours / Day)

1. **Morning (15–20 min):** Watch the video in the YouTube companion list, then listen to the day's EPUB chapter + drill.
2. **T1 — Architect (15–20 min, Manual, NO AI):** Read today's `docs/plan/day-XX/guide.md`, author any day fixtures, and fill in **My Design Decisions** (optionally run `/grill-me`).
3. **T2..T4 — Vertical Agent Tasks (60–90 min):** Execute ONE task at a time from `docs/plan/day-XX/agent-tasks.md` using the `workbench-task-runner` skill (Plan First → Approve → Implement → Task Test → Your Manual Diff Review).
4. **T5 — Break, Audit & Commit (30–45 min, Manual):** Run `workbench-adversarial-review` on `git diff`, execute manual `curl`/`psql`/`redis-cli`/browser checks + intentional failure tests, log 3 bullets in `guide.md`, check off `docs/plan/README.md`, and commit.
