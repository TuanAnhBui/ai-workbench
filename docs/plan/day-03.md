# Day 3 — Eval Harness Foundation (+ Capstone Drill 1)

- **Time Budget:** 2 hours (15m Architect / 60m Build / 45m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** Chip Huyen — *The Pragmatic Engineer interview on AI Engineering*
  - **EPUB:** *AI Engineering Ch. 3: Evaluation Methodology* + **Capstone Drill 1** (splitting deterministic vs. LLM steps; testing probabilistic skills before approval; risks of packing raw chat history).
- **Goal:** Build an automated evaluation runner (`DeterministicEvaluator` + `LLMJudgeEvaluator`) that tests any `DRAFT` workflow against sample inputs and persists an immutable `EvalReport`.

---

## 1. Best Practices & "Why" Notes
- **Deterministic Checks First, LLM Judge Second:** Schema validity, required clinical fields (`diagnosis_code`, `dosage_mg`, `evidence_quote`), and numeric invariants (`severe_adverse_events <= total_notes`, non-negative dosages) are fast, free, and 100% reproducible. Use the LLM judge for faithfulness to the uploaded clinical SOP.
- **Immutable `EvalReport` Rows:** Never overwrite an old eval report. Storing each run as an append-only snapshot lets Day 5's Approval Gate pin `approved_eval_report_id` for full auditability.
- **Service Decoupling:** Keep `services/evals.py` free of FastAPI request objects so it can later run inside CI/CD or nightly batch evals.

---

## 2. Exact Files to Create / Modify
- `fixtures/eval_cases.json` — 3 synthetic clinical note test cases with expected deterministic assertions (note count, required fields, non-empty `evidence_quote`, expected adverse event count).
- `services/workbench-api/src/workbench_api/db/models.py` + Alembic migration — `EvalReport`.
- `services/workbench-api/src/workbench_api/schemas/evals.py` — `EvalCaseResult`, `EvalReportResponse`.
- `services/workbench-api/src/workbench_api/services/evals.py` — `DeterministicEvaluator`, `LLMJudgeEvaluator`, `EvalRunner`.
- `services/workbench-api/src/workbench_api/routers/workflows.py` — `POST /workflows/{id}/eval` & `GET /workflows/{id}/evals`.
- `services/workbench-api/tests/test_day_03.py`.

---

## 3. Concrete Data & API Contracts

### Database Table (`eval_reports`)
`id (UUID PK)`, `tenant_id (TEXT NOT NULL IDX)`, `workflow_version_id (UUID FK)`, `schema_errors (INT)`, `rubric_score (FLOAT)`, `passed (BOOL)`, `details_json (JSONB)`, `created_at (TIMESTAMPTZ)`

### Endpoints & Response Shape
- `POST /api/v1/workbench/workflows/{workflow_id}/eval` → `201 Created`:
```json
{
  "id": "...",
  "workflow_version_id": "...",
  "schema_errors": 0,
  "rubric_score": 4.6,
  "passed": true,
  "cases": [
    {
      "case_id": "case_01_adverse_event_dosage",
      "schema_valid": true,
      "deterministic_errors": [],
      "rubric_score": 4.6,
      "rationale": "All 3 clinical annotations match SOP criteria with verbatim evidence quotes."
    }
  ]
}
```
- `GET /api/v1/workbench/workflows/{workflow_id}/evals` → `200 OK` (ordered newest first).

---

## 4. Step-by-Step Execution Flow (YOU vs. Coding Assistant)

### Phase 1 — YOU (Manual, NO AI) · 15 min
1. [ ] Verify baseline (`make test` green for Days 1–2).
2. [ ] Fill in Section 6 (**15-Min Architect Notes**) below:
   - List 3 concrete deterministic assertions every clinical extraction output must satisfy (e.g., `jsonschema` validity, non-empty `evidence_quote`, `severe_adverse_events <= total_notes`, non-negative `dosage_mg`).
   - Define your 1–5 LLM-as-a-judge rubric criteria (what separates a score `3` from a `4.5`?).
   - Design your **Intentional Break Test**: which exact field will you drop to prove `DeterministicEvaluator` catches it?

### Phase 2 — CODING ASSISTANT Jumps In (You Steer & Review) · 60 min
1. [ ] **Step 2A — Plan Only Prompt:**
   > *"We are building Day 3. Read `AGENTS.md`, `docs/ARCHITECTURE.md`, and `docs/plan/day-03.md` (including my Section 6 Architect Notes). Phase 1 (Plan Only): propose `fixtures/eval_cases.json`, `eval_reports` migration, `DeterministicEvaluator` + `LLMJudgeEvaluator` + `EvalRunner` in `services/evals.py`, endpoints, and `test_day_03.py` intentional-break test. Wait for my approval."*
2. [ ] **Step 2B — [YOU] Approve Plan:** Confirm `eval_reports` rows are append-only (never updated in place) and `services/evals.py` has zero FastAPI imports.
3. [ ] **Step 2C — [CODING ASSISTANT] Implements:** Creates `fixtures/eval_cases.json`, migration, `schemas/evals.py`, `services/evals.py`, `/eval` & `/evals` routes, and `tests/test_day_03.py`; runs `make migrate && make test && make openapi`.
4. [ ] **Step 2D — [YOU] Manual Diff Review:** Read `services/evals.py` carefully—verify `DeterministicEvaluator` actually runs `jsonschema.validate` + numeric checks (not a stub returning `True`), and verify the LLM judge returns structured `{score, rationale, violations}`.

### Phase 3 — YOU Lead Break, Verify & Commit · 45 min
1. [ ] Run `make test` and inspect `test_day_03.py` failure assertion.
2. [ ] Manually trigger `POST /api/v1/workbench/workflows/{id}/eval` in Swagger (`/docs`), then inspect Postgres:
   ```bash
   docker exec -it workbench-postgres psql -U workbench -d workbench -c "SELECT id, schema_errors, rubric_score, passed FROM eval_reports ORDER BY created_at DESC LIMIT 5;"
   ```
3. [ ] Run the **Adversarial Review Prompt** on `git diff`.
4. [ ] Fill in Section 6 Reflection, check off Day 3 in `docs/plan/README.md`, and commit:
   ```bash
   git add -A && git commit -m "day-03: deterministic + LLM-judge eval harness and immutable eval reports" && git push origin main
   ```

---

## 5. Success Criteria & Verification Tests
- [ ] `POST /api/v1/workbench/workflows/{id}/eval` persists an immutable `EvalReport` with per-case details.
- [ ] **Verification Test (Intentional Break):** Mutate a workflow's prompt/output to omit a required clinical field (e.g., `evidence_quote`) or violate `severe_adverse_events <= total_notes`; assert `DeterministicEvaluator` fails deterministically with `schema_errors >= 1` and `passed == False`.
- [ ] **Manual Check:**
  ```bash
  docker exec -it workbench-postgres psql -U workbench -d workbench -c "SELECT id, schema_errors, rubric_score, passed FROM eval_reports ORDER BY created_at DESC LIMIT 5;"
  ```

---

## 6. My 15-Min Architect Notes & Day-End Learning Log
### Architect Notes (Fill Before Coding)
- Edge cases I want to watch:

### Day-End 3-Bullet Reflection (Fill After Verify)
- **What I built:**
- **What surprised me / broke:**
- **1 line for Day 21 RFC:**
