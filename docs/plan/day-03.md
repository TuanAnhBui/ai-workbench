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

## 4. Step-by-Step Build Checklist
- [ ] Author `fixtures/eval_cases.json` with 3 realistic expense test cases.
- [ ] Add `eval_reports` table + Alembic migration (`make migrate`).
- [ ] Implement `DeterministicEvaluator` (`jsonschema.validate` + numeric assertions).
- [ ] Implement `LLMJudgeEvaluator` (1–5 rubric prompt returning strict JSON `{score, rationale, violations}`).
- [ ] Wire `EvalRunner` and expose `/eval` and `/evals` endpoints.
- [ ] Write and run `tests/test_day_03.py`.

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
