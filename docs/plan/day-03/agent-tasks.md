# Day 3 — Coding Assistant Task Specs

> **Trigger one task at a time:**
> ```text
> Use the `workbench-task-runner` skill to execute Task T<N> from `docs/plan/day-03/agent-tasks.md`.
> Read `AGENTS.md` and my Design Decisions in `docs/plan/day-03/guide.md` first.
> Plan first and stop for my approval before editing any files.
> ```

---

## Task T2 — `eval_reports` Migration & Core Evaluators (`Deterministic` + `LLMJudge`)
- **Owner:** Coding Assistant (Review Gate: You)
- **Estimated Time:** 30 min
- **Recommended Skills:** `workbench-task-runner`, `/plan`

### 1. Objective
Have a reliable grading engine that catches structural/math errors deterministically and scores how faithfully a workflow follows clinical guidelines, with permanent storage for every test report.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `services/workbench-api/src/workbench_api/db/models.py` (`EvalReport`)
  - `services/workbench-api/alembic/versions/...` (migration)
  - `services/workbench-api/src/workbench_api/schemas/evals.py` (`EvalCaseResult`, `EvalReportResponse`)
  - `services/workbench-api/src/workbench_api/services/evals.py` (`DeterministicEvaluator`, `LLMJudgeEvaluator`)
  - `services/workbench-api/tests/test_evaluators.py`
- **Out of Scope:** HTTP routes (`T3`), Approval Gate (Day 5), or Frontend.

### 3. Non-Negotiable Constraints
- `services/evals.py` MUST NOT import FastAPI (`Request`, `HTTPException`, etc.).
- `DeterministicEvaluator` validates output JSON against `WorkflowSpec.output_schema` via `jsonschema` AND checks clinical numeric/field invariants (`severe_adverse_events <= total_notes`, non-empty `evidence_quote`, non-negative `dosage_mg`).
- `LLMJudgeEvaluator` calls `llm/client.py` (never raw OpenAI) returning `{score: float (1..5), rationale: str, violations: list[str]}`.

### 4. Concrete Contracts
- Table `eval_reports`: `id (UUID PK)`, `tenant_id (NOT NULL IDX)`, `workflow_version_id (UUID FK)`, `schema_errors (INT)`, `rubric_score (FLOAT)`, `passed (BOOL)`, `details_json (JSONB)`, `created_at (TIMESTAMPTZ)`.
- Pass threshold rule: `passed = (schema_errors == 0 and avg_rubric_score >= 4.0)`.

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  make migrate
  cd services/workbench-api && LLM_MOCK_MODE=true .venv/bin/pytest -v tests/test_evaluators.py
  ```
- **Pass Criteria:**
  - [ ] Valid clinical extraction output passes with `schema_errors == 0`.
  - [ ] Dropping `evidence_quote` or setting `severe_adverse_events > total_notes` deterministically fails with `schema_errors >= 1` and clear error messages.

---

## Task T3 — `EvalRunner` Service & Workflow Eval Endpoints
- **Owner:** Coding Assistant (Review Gate: You)
- **Estimated Time:** 30 min
- **Recommended Skills:** `workbench-task-runner`, `/plan`

### 1. Objective
Allow anyone to trigger an automated test run on a draft workflow against sample clinical cases and inspect the full history of saved pass/fail reports.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `services/workbench-api/src/workbench_api/services/evals.py` (add `EvalRunner`)
  - `services/workbench-api/src/workbench_api/routers/workflows.py` (add `/eval` and `/evals`)
  - `services/workbench-api/tests/test_day_03.py`
- **Out of Scope:** Approval gate (Day 5).

### 3. Non-Negotiable Constraints
- Every query filters by `identity.tenant_id`; unknown `workflow_id` returns `404`.
- Every `POST /eval` creates a **new** `EvalReport` row (never overwrites previous eval runs).

### 4. Concrete Contracts (`/api/v1/workbench`)
- `POST /api/v1/workbench/workflows/{workflow_id}/eval` → `201 EvalReportResponse`
- `GET /api/v1/workbench/workflows/{workflow_id}/evals` → `200 list[EvalReportResponse]` (newest first)

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  make test
  make openapi
  ```
- **Pass Criteria:**
  - [ ] `test_day_03.py` runs `POST /eval` on a valid workflow (`passed == True`) and on an intentionally broken workflow missing a required output field (`schema_errors >= 1`, `passed == False`).
  - [ ] Running `/eval` twice creates 2 distinct immutable rows returned by `GET /evals`.
