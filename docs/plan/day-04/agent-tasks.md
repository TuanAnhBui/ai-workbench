# Day 4 — Coding Assistant Task Specs

> **Trigger one task at a time:**
> ```text
> Use the `workbench-task-runner` skill to execute Task T<N> from `docs/plan/day-04/agent-tasks.md`.
> Read `AGENTS.md` and my Design Decisions in `docs/plan/day-04/guide.md` first.
> Plan first and stop for my approval before editing any files.
> ```

---

## Task T2 — `step_metrics` Table, Latency Middleware & `StepTimer`
- **Owner:** Coding Assistant (Review Gate: You)
- **Estimated Time:** 30 min
- **Recommended Skills:** `workbench-task-runner`, `/plan`

### 1. Objective
Create the `step_metrics` table, add HTTP timing middleware emitting `X-Process-Time-Ms`, and build a reusable async `StepTimer` context manager that records `duration_ms`, token counts, and `ok|error` status.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `services/workbench-api/src/workbench_api/db/models.py` (`StepMetric`)
  - `services/workbench-api/alembic/versions/...` (migration)
  - `services/workbench-api/src/workbench_api/middleware/latency.py` (middleware + `StepTimer`)
  - `services/workbench-api/src/workbench_api/main.py` (register latency middleware)
  - `services/workbench-api/tests/test_step_timer.py`
- **Out of Scope:** `/metrics/latency` endpoint (`T3`) or Frontend (`T4`).

### 3. Non-Negotiable Constraints
- Measure elapsed duration strictly with `time.perf_counter()`, never `datetime.now()`.
- `StepTimer` MUST persist `status="error"` even when an exception occurs inside the `async with` block (and re-raise the exception).
- `StepMetric` inherits `TenantMixin` (`tenant_id NOT NULL`, indexed).

### 4. Concrete Contracts
- Table `step_metrics`: `id (UUID PK)`, `tenant_id (TEXT NOT NULL IDX)`, `run_id (UUID IDX)`, `workflow_version_id (UUID NULL)`, `step_index (INT)`, `step_name (TEXT)`, `duration_ms (FLOAT)`, `input_tokens (INT DEFAULT 0)`, `output_tokens (INT DEFAULT 0)`, `status (TEXT: ok|error)`, `created_at (TIMESTAMPTZ IDX)`.

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  make migrate
  cd services/workbench-api && DATABASE_URL=postgresql+asyncpg://workbench:workbench@localhost:5432/workbench_test REDIS_URL=redis://localhost:6379/1 LLM_MOCK_MODE=true .venv/bin/pytest -v tests/test_step_timer.py
  ```
- **Pass Criteria:**
  - [ ] `GET /healthz` returns a numeric `X-Process-Time-Ms` header.
  - [ ] `StepTimer` persists both `status="ok"` and `status="error"` rows into real `workbench_test` Postgres.

---

## Task T3 — Postgres `percentile_cont` Metrics API & Tail-Latency Proof
- **Owner:** Coding Assistant (Review Gate: You)
- **Estimated Time:** 30 min
- **Recommended Skills:** `workbench-task-runner`, `/plan`

### 1. Objective
Expose `GET /api/v1/workbench/metrics/latency` computing end-to-end and per-step `mean`, `p50`, `p95`, and `p99` inside PostgreSQL, and prove DDIA Ch. 2 tail-latency amplification in `test_day_04.py`.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `services/workbench-api/src/workbench_api/schemas/metrics.py` (`LatencyPercentilesResponse`)
  - `services/workbench-api/src/workbench_api/services/metrics.py` (SQL `percentile_cont` aggregation)
  - `services/workbench-api/src/workbench_api/routers/metrics.py`
  - `services/workbench-api/src/workbench_api/main.py` (register `metrics.router`)
  - `services/workbench-api/tests/test_day_04.py`
- **Out of Scope:** Frontend (`T4`).

### 3. Non-Negotiable Constraints
- Compute percentiles in SQL via `percentile_cont(ARRAY[0.5, 0.95, 0.99])` scoped by `identity.tenant_id` and `window_minutes`.
- Handle empty tables gracefully (return `run_count: 0`, `null`/zero percentiles, HTTP `200`).

### 4. Concrete Contracts
- `GET /api/v1/workbench/metrics/latency?window_minutes=60` → `200`:
  `{"window_minutes": 60, "run_count": 30, "end_to_end_ms": {"mean": ..., "p50": ..., "p95": ..., "p99": ...}, "by_step": [...]}`

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  make test
  make openapi
  ```
- **Pass Criteria:**
  - [ ] **Tail-Latency Amplification Test (`test_day_04.py`):** Simulates 30 runs of a 5-step workflow (~50ms/step, 10% chance of 3,000ms delay) and asserts `end_to_end_ms.p50 < 400` while `end_to_end_ms.p95 > 3000`.

---

## Task T4 — Latency Card UI (`AdminMetrics.tsx`)
- **Owner:** Coding Assistant (Verify Gate: You + `/browser`)
- **Estimated Time:** 20 min
- **Recommended Skills:** `workbench-task-runner`, `modern-web-guidance`, `/browser`

### 1. Objective
Create `AdminMetrics.tsx` displaying `p50 / p95 / p99` end-to-end latency and per-step breakdown cards with clean tab navigation from `WorkbenchChat.tsx`.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `apps/workbench-web/src/api/client.ts` (add `getLatencyMetrics`)
  - `apps/workbench-web/src/pages/AdminMetrics.tsx`
  - `apps/workbench-web/src/App.tsx` (simple top nav tab switching between Chat & Metrics)
- **Out of Scope:** Backend Python files.

### 3. Non-Negotiable Constraints
- Follow `modern-web-guidance`; clearly highlight when `p95 > 1000ms`.

### 4. Concrete Contracts
- Consumes `GET /api/v1/workbench/metrics/latency?window_minutes=60`.

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  cd apps/workbench-web && npm run build
  ```
- **Pass Criteria:**
  - [ ] `npm run build` passes with zero errors; live browser renders `p50 / p95 / p99` cleanly.
