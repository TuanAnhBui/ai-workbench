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

## 4. Step-by-Step Execution Flow (YOU vs. Coding Assistant)

### Phase 1 — YOU (Manual, NO AI) · 20 min
1. [ ] Verify baseline (`make test` green for Days 1–6) and confirm self-hosted SearXNG responds: `curl -s "http://localhost:8080/search?q=ibuprofen&format=json" | head -c 200`.
2. [ ] Fill in Section 6 (**15-Min Architect Notes**) below:
   - Sketch the `WorkflowExecutor` loop: how `deterministic` steps run directly, how `StepCondition` skips a step when false, and how `llm` steps run a bounded tool-calling loop with `max_steps=8`.
   - Define the exact `SearchProvider` interface for `web_search` (`SearXNGProvider` in live mode vs. deterministic mock in `LLM_MOCK_MODE=true`).
   - Note what statuses are blocked from `/run` (`DRAFT`, `PENDING_DEV_REVIEW` → `400`).

### Phase 2 — CODING ASSISTANT Jumps In (You Steer & Review) · 90 min
1. [ ] **Step 2A — Plan Only Prompt:**
   > *"We are building Day 7. Read `AGENTS.md`, `docs/ARCHITECTURE.md`, and `docs/plan/day-07.md` (including my Section 6 Architect Notes). Phase 1 (Plan Only): propose `fixtures/clinical_notes_batch2.csv`, the 6 typed tools in `tools/builtin.py` (including SearXNG-backed `web_search` and `json|csv|markdown` `format_report`), `workflow_runs` migration, `ToolRetriever` + `evaluate_condition` + `WorkflowExecutor` (`max_steps=8`), `WorkflowRunner.tsx`, and `test_day_07.py` infinite-loop guard test. Wait for my approval."*
2. [ ] **Step 2B — [YOU] Approve Plan:** Confirm `StepCondition` evaluation uses explicit operator mapping (zero `eval()`), every step wraps Day 4 `StepTimer`, and `max_steps=8` halts cleanly with `MAX_STEPS_EXCEEDED`.
3. [ ] **Step 2C — [CODING ASSISTANT] Implements:** Writes fixtures, `tools/builtin.py`, migration, `schemas/runs.py`, `services/executor.py`, `routers/runs.py`, `WorkflowRunner.tsx`, and `tests/test_day_07.py`; runs `make migrate && make test && make openapi`.
4. [ ] **Step 2D — [YOU] Manual Diff Review:** Read `services/executor.py` and `tools/builtin.py` carefully—verify: (a) `DRAFT`/`PENDING_DEV_REVIEW` workflows cannot run, (b) `max_steps=8` is strictly enforced, and (c) `web_search` uses `SEARXNG_URL` via `httpx.AsyncClient` with timeout.

### Phase 3 — YOU Lead Break, Verify & Commit · 60 min
1. [ ] Run `make test` and run the **Adversarial Review Prompt** on `git diff`.
2. [ ] **Full Week-1 End-to-End Browser Walkthrough** (`http://localhost:5173`):
   - Upload `clinical_sop_v1.txt` + `clinical_notes_batch1.csv` → Chat/Pack → Run Eval → SME Approve → Switch to `WorkflowRunner.tsx` → Upload `clinical_notes_batch2.csv` → Run Approved Workflow → Inspect structured output (`json`/`csv`/`markdown`) and tool trace!
3. [ ] Fill in Section 6 Reflection, check off Day 7 in `docs/plan/README.md`, and commit:
   ```bash
   git add -A && git commit -m "day-07: bounded agent executor, 6 typed tools with SearXNG web_search & runner UI" && git push origin main
   ```
4. [ ] **Week 1 Wrap-Up:** Before starting Day 8, ask the assistant to enrich `docs/plan/day-08.md` – `day-14.md` with exact schemas/paths matching your live Week 1 codebase!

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
