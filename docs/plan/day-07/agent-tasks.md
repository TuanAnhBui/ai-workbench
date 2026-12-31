# Day 7 — Coding Assistant Task Specs

> **Trigger one task at a time:**
> ```text
> Use the `workbench-task-runner` skill to execute Task T<N> from `docs/plan/day-07/agent-tasks.md`.
> Read `AGENTS.md` and my Design Decisions in `docs/plan/day-07/guide.md` first.
> Plan first and stop for my approval before editing any files.
> ```

---

## Task T2 — Six Typed Approved Tools (`tools/builtin.py` + SearXNG `web_search`)
- **Owner:** Coding Assistant (Review Gate: You)
- **Estimated Time:** 35 min
- **Recommended Skills:** `workbench-task-runner`, `/plan`

### 1. Objective
Provide the agent with 6 reliable, ready-to-use capabilities: reading clinical CSV files, searching active internal guidelines, searching external references via your self-hosted search engine, computing counts/totals, flagging adverse-event rules, and exporting reports as JSON, CSV, or Markdown.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `services/workbench-api/src/workbench_api/tools/builtin.py`
  - `services/workbench-api/tests/test_builtin_tools.py`
- **Out of Scope:** `WorkflowExecutor`, `workflow_runs` migration (`T3`), or Frontend (`T4`).

### 3. Non-Negotiable Constraints
- Every tool defines explicit Pydantic `InputModel`, `OutputModel`, `name`, and `description`.
- The 6 tools are:
  1. `parse_csv` — deterministic CSV parser returning rows + summary stats.
  2. `search_docs` — calls Day 6 `rag.hybrid_search` scoped strictly by `tenant_id` (`is_active=true`).
  3. `web_search` — calls self-hosted SearXNG (`{SEARXNG_URL}/search?q=...&format=json`) via `httpx.AsyncClient(timeout=5.0)` behind `SearchProvider`; returns deterministic clinical reference mock results when `LLM_MOCK_MODE=true`.
  4. `calculate_totals` — deterministic Python counts & summary stats by diagnosis/severity.
  5. `flag_violations` — rule-based clinical criteria & adverse-event flagging.
  6. `format_report` — renders standardized output in `output_format: Literal["json", "csv", "markdown"]`.

### 4. Concrete Contracts
- `BUILTIN_TOOLS: dict[str, ToolSpec]` registry map ready for Day 10 migration to DB-backed `ToolRegistry`.

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  cd services/workbench-api && DATABASE_URL=postgresql+asyncpg://workbench:workbench@localhost:5432/workbench_test REDIS_URL=redis://localhost:6379/1 LLM_MOCK_MODE=true .venv/bin/pytest -v tests/test_builtin_tools.py
  ```
- **Pass Criteria:**
  - [ ] All 6 tools execute cleanly with Pydantic validation, including `web_search` in mock mode and `format_report` in `json`, `csv`, and `markdown`.

---

## Task T3 — Bounded `WorkflowExecutor` (`max_steps=8`), `StepCondition` & Run API
- **Owner:** Coding Assistant (Review Gate: You)
- **Estimated Time:** 45 min
- **Recommended Skills:** `workbench-task-runner`, `/plan` *(run `/compact` after T3)*

### 1. Objective
Allow users to run an approved workflow end-to-end on fresh clinical data—following conditional rules, choosing the right tools, timing every step, blocking unapproved workflows, and safely halting if an AI ever gets stuck in a loop.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `services/workbench-api/src/workbench_api/db/models.py` (`WorkflowRun`)
  - `services/workbench-api/alembic/versions/...` (migration)
  - `services/workbench-api/src/workbench_api/schemas/runs.py` (`RunCreateRequest`, `RunResponse`)
  - `services/workbench-api/src/workbench_api/services/executor.py` (`ToolRetriever`, `evaluate_condition`, `WorkflowExecutor`)
  - `services/workbench-api/src/workbench_api/routers/runs.py`
  - `services/workbench-api/src/workbench_api/main.py` (register `runs.router`)
  - `services/workbench-api/tests/test_day_07.py`
- **Out of Scope:** Crash-resume checkpointing (Day 18), SSE streaming (Day 19), Frontend (`T4`).

### 3. Non-Negotiable Constraints
- `POST /workflows/{id}/run` MUST reject `DRAFT`, `PENDING_DEV_REVIEW`, and `ARCHIVED` workflows with HTTP `400`.
- `evaluate_condition` uses explicit safe operator lookup (`eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `contains`) — **zero `eval()`**.
- Wrap every executed step with Day 4 `StepTimer`.
- Enforce strict `max_steps=8` loop guard; when exceeded, persist `status="FAILED"`, `step_count=8`, `error_message="MAX_STEPS_EXCEEDED: ..."`.

### 4. Concrete Contracts (`/api/v1/workbench`)
- Table `workflow_runs`: `id (UUID PK)`, `tenant_id (NOT NULL IDX)`, `workflow_id (UUID FK)`, `workflow_version_id (UUID FK)`, `status (TEXT: PENDING|RUNNING|COMPLETED|FAILED|AWAITING_REVIEW)`, `input_file_id (UUID NULL)`, `output_json (JSONB NULL)`, `step_count (INT DEFAULT 0)`, `error_message (TEXT NULL)`, `created_at (TIMESTAMPTZ)`.
- `POST /api/v1/workbench/workflows/{workflow_id}/run` → `201 RunResponse` (or `400` / `404`)
- `GET /api/v1/workbench/runs/{run_id}` → `200 RunResponse` (or `404`)

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  make migrate
  make test
  make openapi
  ```
- **Pass Criteria:**
  - [ ] Running a `DRAFT` or `PENDING_DEV_REVIEW` workflow returns HTTP `400`.
  - [ ] Running an `APPROVED` workflow on `fixtures/clinical_notes_batch2.csv` executes steps (including `StepCondition` skip/run check, `search_docs`, `web_search`, and `format_report`) and returns `status="COMPLETED"`.
  - [ ] **Infinite Loop Guard Test (`test_day_07.py`):** Looping mock LLM halts cleanly at `step_count == 8` with `status == "FAILED"` and `MAX_STEPS_EXCEEDED`.

---

## Task T4 — Approved Workflow Runner UI (`WorkflowRunner.tsx`)
- **Owner:** Coding Assistant (Verify Gate: You + `/browser`)
- **Estimated Time:** 30 min
- **Recommended Skills:** `workbench-task-runner`, `modern-web-guidance`, `/browser`

### 1. Objective
Give clinical specialists a dedicated browser screen to choose an approved workflow, upload a new batch of clinical notes, pick their preferred report format, run the workflow, and view the finished results alongside the steps taken.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `apps/workbench-web/src/api/client.ts` (add `runWorkflow`, `getRun`)
  - `apps/workbench-web/src/pages/WorkflowRunner.tsx`
  - `apps/workbench-web/src/App.tsx` (add Runner tab)
- **Out of Scope:** SSE streaming (Day 19), Backend Python files.

### 3. Non-Negotiable Constraints
- Follow `modern-web-guidance`; show clear loading indicator, error states (`400`/`500`), and formatted output viewer.

### 4. Concrete Contracts
- Consumes `GET /workflows`, `POST /workflows/{id}/run`, `GET /runs/{id}`.

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  cd apps/workbench-web && npm run build
  ```
- **Pass Criteria:**
  - [ ] `npm run build` succeeds with 0 TS errors.
  - [ ] Full Week-1 end-to-end flow works live in Chrome (`http://localhost:5173`).
