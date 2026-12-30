# Day 7 — Bounded Tool-Calling Agent Executor + `web_search` (+ Capstone Drill 3)

- **Time Budget:** 3 hours (Heavy Runtime Day: 20m Architect / 90m Build / 60m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** Anthropic — *Building Effective Agents* & ByteByteGo — *RAG Architecture Explained*
  - **EPUB:** *AI Engineering Ch. 5–6: Prompt Engineering, RAG & Agents* + **Capstone Drill 3** (polyglot data models; RAG vs. stuffing 100-page PDFs; preventing tool-selection confusion and runaway agent loops).
- **Goal:** Execute an `APPROVED` workflow on new data (`clinical_notes_batch2.csv`) using a top-K `ToolRetriever`, declarative `StepCondition` (`if/else`) evaluation, 6 typed Approved Tools (including internal `search_docs`, external `web_search`, and multi-format `format_report` supporting `json | csv | markdown`), and a strict `max_steps=8` budget.

---

## 1. Best Practices & "Why" Notes
- **Separate Tools from the Executor:** Put tool implementations in `tools/builtin.py` with explicit Pydantic input/output schemas. That clean boundary makes Day 10 (immutable versioned `ToolRegistry` + HTTP/MCP adapters) and Day 16 (Docker sandboxed tools) plug in effortlessly.
- **Internal RAG vs. Self-Hosted External Web Search:** Give the agent both `search_docs` (internal company policies via Day 6 Hybrid RAG) and `web_search` (self-hosted **SearXNG** running in `infra/docker-compose.yml` via `SEARXNG_URL` behind a `SearchProvider` interface, mocked deterministically when `LLM_MOCK_MODE=true`)—zero 3rd-party search API keys, full control over egress & Day 17 PII/PHI scrubbing.
- **Hard Execution Budget (`max_steps=8`):** Always bound agent loops with a deterministic step counter and structured failure (`MAX_STEPS_EXCEEDED`) so a confused LLM can never burn infinite tokens.

---

## 2. Exact Files to Create / Modify
- `fixtures/clinical_notes_batch2.csv` — New batch of synthetic clinical notes for repeatable production execution.
- `services/workbench-api/src/workbench_api/tools/builtin.py` — 6 typed Approved Tools:
  1. `parse_csv` (deterministic CSV parser)
  2. `search_docs` (Day 6 Hybrid RAG over active internal clinical guidelines)
  3. `web_search` (self-hosted SearXNG JSON API at `SEARXNG_URL` via `httpx.AsyncClient` + deterministic mock when `LLM_MOCK_MODE=true`)
  4. `calculate_totals` (deterministic Python counts & summary stats by diagnosis/severity)
  5. `flag_violations` (rule-based clinical criteria & adverse-event flagging)
  6. `format_report` (standardized structured export supporting `output_format: "json" | "csv" | "markdown"`)
- `services/workbench-api/src/workbench_api/db/models.py` + Alembic migration — `WorkflowRun`.
- `services/workbench-api/src/workbench_api/schemas/runs.py` — `RunCreateRequest`, `RunResponse`.
- `services/workbench-api/src/workbench_api/services/executor.py` — `ToolRetriever`, declarative `evaluate_condition(StepCondition, state)`, and `WorkflowExecutor` (`max_steps=8` + Day 4 `StepTimer`).
- `services/workbench-api/src/workbench_api/routers/runs.py` — `POST /api/v1/workbench/workflows/{id}/run` & `GET /api/v1/workbench/runs/{run_id}`.
- `apps/workbench-web/src/pages/WorkflowRunner.tsx` — Select Approved Workflow, upload `clinical_notes_batch2.csv`, click **Run**, inspect structured output (`json`/`csv`/`markdown`) + tool trace.
- `services/workbench-api/tests/test_day_07.py`.

---

## 3. Concrete Data & API Contracts

### Database Table (`workflow_runs`)
`id (UUID PK)`, `tenant_id (TEXT NOT NULL IDX)`, `workflow_id (UUID FK)`, `workflow_version_id (UUID FK)`, `status (TEXT: PENDING|RUNNING|COMPLETED|FAILED|AWAITING_REVIEW)`, `input_file_id (UUID NULL)`, `output_json (JSONB NULL)`, `step_count (INT DEFAULT 0)`, `error_message (TEXT NULL)`, `created_at (TIMESTAMPTZ)`

### Endpoints
- `POST /api/v1/workbench/workflows/{workflow_id}/run` → rejects `DRAFT` and `PENDING_DEV_REVIEW` workflows with `400`; executes `APPROVED` workflow and returns `RunResponse` (`201`).
- `GET /api/v1/workbench/runs/{run_id}` → returns full run status, `step_count`, `output_json`, and recorded step traces.

---

## 4. Step-by-Step Build Checklist
- [ ] Create `fixtures/clinical_notes_batch2.csv`.
- [ ] Implement all 6 typed tools in `tools/builtin.py` (including `web_search` with mock mode).
- [ ] Add `workflow_runs` migration (`make migrate`).
- [ ] Implement `ToolRetriever`, `evaluate_condition`, and `WorkflowExecutor` (`max_steps=8`, `StepTimer`).
- [ ] Expose `/workflows/{id}/run` and `/runs/{id}`; build `WorkflowRunner.tsx`.
- [ ] Write and run `tests/test_day_07.py`.

---

## 5. Success Criteria & Verification Tests
- [ ] Attempting to run a `DRAFT` or `PENDING_DEV_REVIEW` workflow returns HTTP `400`.
- [ ] Running an `APPROVED` workflow on `clinical_notes_batch2.csv` evaluates `StepCondition`, executes deterministic + LLM steps (including `search_docs` and `web_search`), and produces valid standardized output (`json`/`csv`/`markdown`).
- [ ] **Verification Test (Infinite Loop Guard):** Trigger a looping mock LLM that keeps calling `search_docs` forever; confirm executor halts cleanly at `step_count == 8` with `status == "FAILED"` and `error_message` containing `MAX_STEPS_EXCEEDED`.
- [ ] **Week 1 Milestone:** Full browser flow works end-to-end: Upload → Chat → Pack → Eval → Approve → Run on new CSV. *(After today, enrich `day-08.md` – `day-14.md` to match your live codebase!)*

---

## 6. My 15-Min Architect Notes & Day-End Learning Log
### Architect Notes (Fill Before Coding)
- Edge cases I want to watch:

### Day-End 3-Bullet Reflection (Fill After Verify)
- **What I built:**
- **What surprised me / broke:**
- **1 line for Day 21 RFC:**
