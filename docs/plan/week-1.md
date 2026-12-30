# Week 1 Detailed Build Plan (Days 1–7): Core Workbench, Eval Gate, Hybrid RAG & Agent Loop

> **Prerequisite:** Complete [Day 0: Repo Structure & Environment Setup](../REPO_AND_ENV_SETUP.md) so `infra/docker-compose.yml` (Postgres + Redis), `services/workbench-api/.venv`, and `.env` are already running.
> **Week 1 Goal:** By the end of Day 7, a non-tech user can upload a policy document and CSV, chat to define rules, pack a strict `WorkflowSpec`, gate it through deterministic + LLM-judge evals, search active policy documents via hybrid RAG, and run an approved workflow through a bounded, observable tool-calling loop.

*Path shorthand used below:* `API = services/workbench-api/src/workbench_api` | `TESTS = services/workbench-api/tests` | `WEB = apps/workbench-web/src`

---

## Day 1 — Service Skeleton, Pluggable Identity & Workbench Chat API
- **Course Theory:** *AI Engineering Ch. 1* (Three layers of the AI stack; why AI apps need iterative evaluation and clear boundaries vs. traditional CRUD).
- **Applied to Capstone:** Stand up the FastAPI service (`workbench_api`) with platform-ready health probes, pluggable identity, and the foundational multi-turn chat + file-upload session loop.
- **Best Practice & Placement Note:** Put `IdentityContext` in `auth/provider.py` and `TenantMixin` in `db/base.py` on Day 1. Putting identity extraction in a dedicated provider instead of reading `request.headers` inside routers means swapping header auth for corporate SSO/JWT later touches **one file**. Keeping `schemas/chat.py` separate from `db/models.py` prevents leaking DB internals into your public OpenAPI contract.

### Exact Files to Write
1. **Fixtures (`fixtures/`):**
   - `fixtures/expense_policy_v1.txt` (meal cap \$75, receipt required >\$25, flights >\$800 need VP approval, alcohol non-reimbursable).
   - `fixtures/expenses_jan.csv` (15–20 rows with 3 deliberate policy violations).
2. **Backend Service (`services/workbench-api/`):**
   - `API/config.py`: Pydantic `BaseSettings` reading `.env`.
   - `API/auth/provider.py`: `IdentityContext(tenant_id, user_id, role)` + `get_identity()` dependency (`AUTH_MODE=header` reads `X-Tenant-Id`, `X-User-Id`, `X-User-Role`, defaulting to `tenant_demo` / `user_demo` / `non_tech_user` in local mode).
   - `API/db/base.py` & `API/db/session.py`: `DeclarativeBase`, `TenantMixin` (`tenant_id` indexed column), async SQLAlchemy engine + session factory.
   - `API/db/models.py`: `ChatSession`, `ChatMessage`, `UploadedFile` (all inheriting `TenantMixin`).
   - `services/workbench-api/alembic/` + initial migration (`alembic init -t async alembic`).
   - `API/llm/client.py`: thin async wrapper around the `openai` SDK supporting live calls + `LLM_MOCK_MODE=true`.
   - `API/schemas/chat.py`: Pydantic request/response models (`SessionCreate`, `SessionResponse`, `UploadResponse`, `ChatTurnRequest`, `ChatTurnResponse`).
   - `API/services/chat.py`: file text extraction (`.txt`, `.csv`, `.pdf` via `pypdf`), raw file persistence behind a thin `BlobStore` interface (`LocalBlobStore` now → `AzureBlobStore` on AKS), session/turn persistence, and context injection.
   - `API/routers/chat.py` (mounted at `/api/v1/workbench`):
     - `POST /api/v1/workbench/sessions`
     - `POST /api/v1/workbench/sessions/{session_id}/uploads`
     - `POST /api/v1/workbench/sessions/{session_id}/chat`
     - `GET /api/v1/workbench/sessions/{session_id}`
   - `API/main.py`: FastAPI app factory, CORS, `X-Request-Id` middleware, `/healthz`, `/readyz` (pings Postgres + Redis).
3. **Reference Frontend (`apps/workbench-web/`):**
   - Scaffold Vite + React + TypeScript + Tailwind (`npm create vite@latest`).
   - `WEB/api/client.ts`: typed `fetch` wrapper injecting `X-Tenant-Id`, `X-User-Id`, `X-User-Role`.
   - `WEB/pages/WorkbenchChat.tsx`: chat window, file upload dropzone, and attached file metadata sidebar.
4. **Tests (`TESTS/`):**
   - `TESTS/test_day_01.py` (health probes + upload + 5-turn chat + session reload; always pass explicit `X-Tenant-Id: tenant_demo` header in tests from Day 1 so strict Day 12 enforcement never breaks earlier tests).

### Step-by-Step Build Checklist
- [ ] Create `fixtures/expense_policy_v1.txt` and `fixtures/expenses_jan.csv`.
- [ ] Implement `config.py`, `auth/provider.py`, `db/`, `llm/client.py`, and initial Alembic migration (`make migrate`).
- [ ] Implement `schemas/chat.py`, `services/chat.py`, `routers/chat.py`, and `main.py` (`/healthz`, `/readyz`).
- [ ] Scaffold `apps/workbench-web/` and wire `WorkbenchChat.tsx` to FastAPI; export `contracts/openapi.json` (`make openapi`).
- [ ] Run `make test` and verify `TESTS/test_day_01.py` passes.

### Day 1 Success Criteria
- [ ] `GET /healthz` returns `200` and `GET /readyz` verifies live Postgres + Redis connections.
- [ ] Uploading `expense_policy_v1.txt` and `expenses_jan.csv` stores extracted text and metadata scoped by `tenant_id` and `session_id`.
- [ ] Running a 5-turn chat persists all 10 messages and the assistant accurately references both uploaded files.
- [ ] **Verification Test (`test_day_01.py`):** Passes end-to-end upload + 5-turn chat + reload assertion against real Postgres.
- [ ] `contracts/openapi.json` exports cleanly and `WorkbenchChat.tsx` completes one chat + upload flow in the browser.

---

## Day 2 — Structured Chat-to-Workflow Packer
- **Course Theory:** *AI Engineering Ch. 2* (Sampling, temperature, structured outputs, and why probabilistic generation must be constrained into deterministic contracts).
- **Applied to Capstone:** Compile messy, multi-turn user chats into a strict, validated `WorkflowSpec` JSON separating deterministic steps from LLM steps.
- **Best Practice & Placement Note:** Place `WorkflowSpec` in `API/schemas/workflow.py` and export its JSON Schema to `contracts/workflow_spec.schema.json`. Storing the compiled spec in a PostgreSQL `JSONB` column (`workflow_versions.spec_json`) while keeping `status` and `version_lock` as relational columns on `workflows` gives you strict transactional governance *and* flexible step definitions (previewing DDIA Ch. 3).

### Exact Files to Write
- `API/schemas/workflow.py`:
  - `StepCondition` (`field: str`, `op: Literal["eq", "neq", "gt", "gte", "lt", "lte", "contains"]`, `value: Any`) for safe declarative `if/else` branching without `eval()`.
  - `WorkflowStep` (`step_type: Literal["deterministic", "llm", "human_review"]`, `step_id`, `name`, `tool_name`, `instruction`, `input_refs`, `output_key`, `condition: Optional[StepCondition] = None`).
  - `WorkflowSpec` (`slug: str`, `name`, `description`, `input_schema: dict`, `output_schema: dict`, `ui_config: dict`, `constraints: list[str]`, `steps: list[WorkflowStep]`) — `slug` + `input_schema` + `ui_config` let the future frontend team render a **dedicated page (`/workflows/:slug`)** for every Approved Workflow.
- `API/db/models.py` + Alembic migration: `Workflow(id, tenant_id, slug, name, status, current_version, version_lock, created_at)` (`UNIQUE(tenant_id, slug)`) and `WorkflowVersion(id, workflow_id, tenant_id, version, spec_json JSONB, source_session_id, created_at)`.
- `API/services/packer.py`: `PackerService` calling `llm/client.py` with structured output / JSON Schema enforcement (`temperature=0`) + up to 2 validation-error retries.
- `API/routers/workflows.py`:
  - `POST /api/v1/workbench/sessions/{session_id}/pack` → creates `DRAFT` v1.
  - `GET /api/v1/workbench/workflows`, `GET /api/v1/workbench/workflows/{workflow_id}`, and `GET /api/v1/workbench/workflows/by-slug/{slug}`.
- `WEB/pages/WorkbenchChat.tsx`: add **"Pack into Workflow"** button rendering `WorkflowSpec` steps (color-coded `deterministic` vs. `llm`) and `DRAFT` badge.
- `TESTS/test_day_02.py`.

### Step-by-Step Build Checklist
- [ ] Define strict Pydantic v2 `WorkflowSpec` + `WorkflowStep` models (unique `step_id`s, >= 1 step).
- [ ] Add `workflows` and `workflow_versions` tables via Alembic migration (`make migrate`).
- [ ] Implement `PackerService` with structured outputs and Pydantic retry loop.
- [ ] Expose `/pack` and `/workflows` routes, export `contracts/workflow_spec.schema.json`, and wire the UI button.
- [ ] Write and run `TESTS/test_day_02.py`.

### Day 2 Success Criteria
- [ ] Packing a session always returns a validated `WorkflowSpec` (HTTP `201`) or a structured `422`—never raw unparsed text.
- [ ] Packed spec clearly separates `deterministic` steps (`parse_csv`, `calculate_totals`) from `llm` steps (`classify_policy_violations`).
- [ ] **Verification Test (Contradiction Test):** Feed a 10-turn chat where turn 2 sets meal cap to `\$50` and turn 7 overrides it to `\$80`; assert packed `WorkflowSpec.constraints` reflects `\$80` and does **not** retain `\$50`.

---

## Day 3 — Eval Harness Foundation (+ Capstone Drill 1)
- **Course Theory:** *AI Engineering Ch. 3* (Evaluation methodology: programmatic/exact checks vs. LLM-as-a-judge rubrics).
- **Applied to Capstone:** Build an automated eval runner that tests any `DRAFT` workflow against sample inputs before humans trust it.
- **Best Practice & Placement Note:** Keep `services/evals.py` decoupled from HTTP routers so the exact same `EvalRunner` can later be invoked from CI/CD pipelines or nightly batch jobs (DDIA Ch. 11) without duplicating logic. Always persist `EvalReport` rows as **append-only / immutable** so approvals reference an exact audit snapshot.

### Exact Files to Write
- `fixtures/eval_cases.json`: 3 sample expense datasets + expected deterministic assertions.
- `API/db/models.py` + Alembic migration: `EvalReport(id, workflow_version_id, tenant_id, schema_errors, rubric_score, passed, details_json, created_at)`.
- `API/schemas/evals.py`: `EvalCaseResult`, `EvalReportResponse`.
- `API/services/evals.py`: `DeterministicEvaluator` (`jsonschema` + numeric invariants like `flagged_total <= grand_total`), `LLMJudgeEvaluator` (1–5 rubric with structured rationale), and `EvalRunner`.
- `API/routers/workflows.py`:
  - `POST /api/v1/workbench/workflows/{workflow_id}/eval`
  - `GET /api/v1/workbench/workflows/{workflow_id}/evals`
- `TESTS/test_day_03.py`.

### Step-by-Step Build Checklist
- [ ] Create `fixtures/eval_cases.json` with 3 canonical test cases.
- [ ] Add `eval_reports` migration and Pydantic schemas.
- [ ] Implement `DeterministicEvaluator`, `LLMJudgeEvaluator`, and `EvalRunner`.
- [ ] Wire endpoints and run `TESTS/test_day_03.py`.

### Day 3 Success Criteria
- [ ] `POST /api/v1/workbench/workflows/{id}/eval` persists an immutable `EvalReport` with per-case deterministic results and LLM judge scores.
- [ ] **Verification Test (Intentional Break):** Omit a required output field (e.g., `violation_reason`) in a workflow output/constraint and confirm `DeterministicEvaluator` fails deterministically with `schema_errors >= 1` and `passed == False`.

---

## Day 4 — Latency Percentiles & Observability
- **Course Theory:** *DDIA Ch. 1–2* (Reliability, maintainability, tail latency amplification, p50/p95/p99 SLOs).
- **Applied to Capstone:** Instrument every HTTP request and workflow step with structured timing + token telemetry and expose real percentile aggregates.
- **Best Practice & Placement Note:** Put HTTP timing in `API/middleware/latency.py` (cross-cutting concern) and step timing in a reusable `StepTimer` async context manager so every future service (RAG, tools, LLM calls) gets uniform telemetry with a 1-line `async with StepTimer(...):`. Compute percentiles in PostgreSQL via `percentile_cont` instead of loading thousands of rows into Python memory.

### Exact Files to Write
- `API/db/models.py` + Alembic migration: `StepMetric(id, tenant_id, run_id, workflow_version_id, step_index, step_name, duration_ms, input_tokens, output_tokens, status, created_at)`.
- `API/middleware/latency.py`: HTTP request timing middleware + `StepTimer` context manager.
- `API/schemas/metrics.py`: `LatencyPercentilesResponse`.
- `API/routers/metrics.py`: `GET /api/v1/workbench/metrics/latency?window_minutes=60` (SQL `percentile_cont(ARRAY[0.5, 0.95, 0.99])`).
- `WEB/pages/AdminMetrics.tsx`: compact `p50 / p95 / p99` latency card.
- `TESTS/test_day_04.py`.

### Step-by-Step Build Checklist
- [ ] Add `step_metrics` migration and register `latency.py` middleware in `main.py`.
- [ ] Implement `StepTimer` and `GET /api/v1/workbench/metrics/latency`.
- [ ] Add latency card in `AdminMetrics.tsx`.
- [ ] Write and run `TESTS/test_day_04.py` with a 3-second fault-injection helper.

### Day 4 Success Criteria
- [ ] Every instrumented step logs `duration_ms`, `input_tokens`, `output_tokens`, and `status`.
- [ ] `GET /api/v1/workbench/metrics/latency` returns accurate `p50`, `p95`, and `p99`.
- [ ] **Verification Test (Tail Latency Amplification):** Simulate 30 runs of a 5-step workflow (~50ms/step) with a 3,000ms delay injected on 10% of tool calls; assert `p50` stays near ~250ms while `p95` spikes above 3,000ms.

---

## Day 5 — Pre-Approval Eval Gate (+ Capstone Drill 2)
- **Course Theory:** *AI Engineering Ch. 4* (Evaluating AI systems in production, release gates, actionable failure reporting).
- **Applied to Capstone:** Block promotion from `DRAFT` → `APPROVED` unless an immutable `EvalReport` for the exact version passes threshold (`schema_errors == 0` and `rubric_score >= 4.0`).
- **Best Practice & Placement Note:** Enforce the approval state transition inside `services/workflows.py` (never just in the frontend UI!), returning a structured `400` error payload listing the exact failing assertions so any client (web UI, CLI, or platform API) gets the same safety guarantee.

### Exact Files to Write
- `API/db/models.py` + Alembic migration: add `approved_eval_report_id` (FK to `eval_reports.id`) and `approved_at` to `workflow_versions`.
- `API/services/workflows.py`: `approve_workflow(tenant_id, workflow_id)` gate logic.
- `API/routers/workflows.py`: `POST /api/v1/workbench/workflows/{workflow_id}/approve`.
- `WEB/pages/WorkbenchChat.tsx`: add **"Run Eval"** + **"Approve Workflow"** buttons and pass/fail breakdown panel.
- `TESTS/test_day_05.py`.

### Step-by-Step Build Checklist
- [ ] Add migration for `approved_eval_report_id` and `approved_at`.
- [ ] Implement `approve_workflow` gate and expose `/approve` route.
- [ ] Build the Eval Breakdown + Approve UI panel in `WorkbenchChat.tsx`.
- [ ] Write and run `TESTS/test_day_05.py`.

### Day 5 Success Criteria
- [ ] Approving a `DRAFT` workflow with no eval report returns HTTP `400`.
- [ ] **Verification Test (Gate Rejection):** Attempt to approve a workflow whose latest `EvalReport` has `rubric_score = 3.2` or `schema_errors = 1`; confirm HTTP `400` with actionable failure details and status remains `DRAFT`.
- [ ] With a passing eval (`schema_errors == 0`, `rubric_score >= 4.0`), `/approve` returns HTTP `200` and flips status to `APPROVED`.

---

## Day 6 — Multi-Model Postgres Schema & Hybrid RAG
- **Course Theory:** *DDIA Ch. 3* (Relational vs. Document vs. Graph data models; matching indexes to access patterns).
- **Applied to Capstone:** Add `document_chunks` using `pgvector` semantic search + `tsvector` BM25 full-text search fused via Reciprocal Rank Fusion (RRF) with strict metadata pre-filtering (`tenant_id`, `department`, `is_active=true`).
- **Best Practice & Placement Note:** Always **pre-filter** `WHERE tenant_id = :t AND is_active = true` *inside* the SQL query before `ORDER BY embedding <=> :vec LIMIT 20`—never post-filter in Python (which wastes recall and risks leaking retired or cross-tenant chunks).

### Exact Files to Write
- `fixtures/expense_policy_v2.txt` (updated meal limit to `\$100`).
- `API/db/models.py` + Alembic migration: `CREATE EXTENSION IF NOT EXISTS vector;`, `DocumentChunk(id, document_id, tenant_id, department, is_active, chunk_index, content, embedding Vector(1536), search_vector TSVECTOR, metadata_json, created_at)` + `GIN` index on `search_vector` and `HNSW` index on `embedding`.
- `API/services/rag.py`: chunking (400 tokens / 50 overlap), embedding generation (deterministic hash-vector in `LLM_MOCK_MODE=true`), `hybrid_search(...)` with RRF (`1 / (60 + rank)`), and `retire_document(...)`.
- `API/routers/rag.py`: `POST /api/v1/workbench/rag/search` and `PATCH /api/v1/workbench/documents/{doc_id}/retire`.
- `API/services/chat.py`: trigger `rag.ingest_document(...)` automatically on file upload.
- `TESTS/test_day_06.py`.

### Step-by-Step Build Checklist
- [ ] Add `document_chunks` migration with `vector` extension, `GIN`, and `HNSW` indexes (`make migrate`).
- [ ] Implement chunking, embeddings, `hybrid_search` (RRF), and `retire_document` in `services/rag.py`.
- [ ] Hook ingestion into upload flow and expose `/rag/search` and `/documents/{id}/retire`.
- [ ] Write and run `TESTS/test_day_06.py`.

### Day 6 Success Criteria
- [ ] Uploading a policy doc automatically populates `document_chunks` with both `embedding` and `search_vector`.
- [ ] Hybrid search finds both exact policy codes (BM25) and paraphrased queries (vector).
- [ ] **Verification Test (Retired Policy Isolation):** Upload `expense_policy_v1.txt`, retire it (`is_active=false`), upload `expense_policy_v2.txt`, query `"meal reimbursement limit"`, and assert **zero** returned chunks come from `v1`.

---

## Day 7 — Bounded Tool-Calling Agent Executor Loop (+ Capstone Drill 3)
- **Course Theory:** *AI Engineering Ch. 5–6* (Prompting, RAG integration, tool calling, bounded agent loops).
- **Applied to Capstone:** Execute an `APPROVED` workflow on newly uploaded data (`fixtures/expenses_feb.csv`) using a top-K tool retriever and a strict `max_steps=8` budget.
- **Best Practice & Placement Note:** Isolate built-in tools in `API/tools/builtin.py` with explicit Pydantic input/output models. Keeping tool implementations separate from `services/executor.py` makes Day 10 (immutable versioned `ToolRegistry`) and Day 16 (Docker sandboxed tools) drop in cleanly behind the same tool interface.

### Exact Files to Write
- `fixtures/expenses_feb.csv` (new month's dataset for repeatable execution).
- `API/tools/builtin.py`: 6 typed Approved Tools (`parse_csv`, `search_docs` [internal Hybrid RAG], `web_search` [external internet search via pluggable Tavily/Serper/Bing API with deterministic mock in `LLM_MOCK_MODE=true`], `calculate_totals`, `flag_violations`, `format_report`).
- `API/db/models.py` + Alembic migration: `WorkflowRun(id, workflow_id, workflow_version_id, tenant_id, status, input_file_id, output_json, step_count, error_message, created_at)`.
- `API/schemas/runs.py`: `RunCreateRequest`, `RunResponse`.
- `API/services/executor.py`: `ToolRetriever` (top-K tool selection) + `WorkflowExecutor` (evaluates optional `StepCondition` for safe `if/else` skipping, runs `deterministic` steps directly, `llm` steps in a bounded loop with `max_steps=8` + `StepTimer`).
- `API/routers/runs.py`: `POST /api/v1/workbench/workflows/{workflow_id}/run` (requires `APPROVED`) and `GET /api/v1/workbench/runs/{run_id}`.
- `WEB/pages/WorkflowRunner.tsx`: pick Approved Workflow, upload `expenses_feb.csv`, click **Run**, view structured report + tool call trace.
- `TESTS/test_day_07.py`.

### Step-by-Step Build Checklist
- [ ] Create `fixtures/expenses_feb.csv` and implement the 5 built-in tools in `API/tools/builtin.py`.
- [ ] Add `workflow_runs` migration and implement `ToolRetriever` + `WorkflowExecutor` (`max_steps=8`).
- [ ] Expose `/run` and `/runs/{id}` endpoints and build `WorkflowRunner.tsx`.
- [ ] Write and run `TESTS/test_day_07.py`.

### Day 7 Success Criteria
- [ ] Attempting to run a `DRAFT` workflow returns HTTP `400`.
- [ ] Running an `APPROVED` workflow on `expenses_feb.csv` executes deterministic + LLM steps and outputs a valid compliance report.
- [ ] **Verification Test (Infinite Loop Guard):** Trigger a looping prompt/mock LLM that calls `search_docs` indefinitely; confirm executor halts cleanly at `step_count == 8` with `status = "FAILED"` and structured error `MAX_STEPS_EXCEEDED`.
- [ ] **Week 1 Milestone:** Full end-to-end flow works in `apps/workbench-web`: Upload → Chat → Pack → Eval → Approve → Run on new CSV.
