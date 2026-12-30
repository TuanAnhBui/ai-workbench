# Day 5 — Pre-Approval Eval Gate (+ Capstone Drill 2)

- **Time Budget:** 2 hours (15m Architect / 60m Build / 45m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** Hamel Husain / Eugene Yan — *LLM Evals in Practice*
  - **EPUB:** *AI Engineering Ch. 4: Evaluate AI Systems* + **Capstone Drill 2** (why mean latency hides pain; silent HTTP-200 business failures; automated quality gates before approval).
- **Goal:** Enforce a hard server-side Eval Gate on `POST /api/v1/workbench/workflows/{id}/approve` so no `DRAFT` workflow can become `APPROVED` unless its latest immutable `EvalReport` has `schema_errors == 0` and `rubric_score >= 4.0`.

---

## 1. Best Practices & "Why" Notes
- **Server-Side Gate Only:** Never rely on disabling an "Approve" button in React. Enforce the gate inside `services/workflows.py` so any caller (UI, CLI, API) is blocked with an actionable `400` error.
- **Pin Exact `approved_eval_report_id`:** Link `workflow_versions.approved_eval_report_id` directly to the passing `EvalReport` row so auditors can prove *which* eval run authorized production promotion.
- **Friday Week-1 Demo Checkpoint:** After today, you have your first demoable internal slice (`Upload → Chat → Pack → Eval → Approve`) + clean `contracts/openapi.json` to share with your frontend team!

---

## 2. Exact Files to Create / Modify
- `services/workbench-api/src/workbench_api/db/models.py` + Alembic migration — add `approved_eval_report_id (UUID FK NULL)` and `approved_at (TIMESTAMPTZ NULL)` to `workflow_versions`.
- `services/workbench-api/src/workbench_api/services/workflows.py` — `approve_workflow(session, tenant_id, workflow_id)` gate logic.
- `services/workbench-api/src/workbench_api/routers/workflows.py` — `POST /api/v1/workbench/workflows/{workflow_id}/approve`.
- `apps/workbench-web/src/pages/WorkbenchChat.tsx` — Add **"Run Eval"** + **"Approve Workflow"** buttons and pass/fail breakdown panel.
- `services/workbench-api/tests/test_day_05.py`.

---

## 3. Concrete Data & API Contracts

### Approval Gate Responses
- **Failing Eval (`400 Bad Request`):**
```json
{
  "detail": {
    "code": "EVAL_GATE_FAILED",
    "message": "Workflow cannot be approved until eval gate passes.",
    "reasons": [
      "schema_errors is 1 (must be 0)",
      "rubric_score is 3.2 (must be >= 4.0)"
    ],
    "eval_report_id": "..."
  }
}
```
- **Passing Eval (`200 OK`):** Returns `WorkflowResponse` with `status: "APPROVED"`, `approved_eval_report_id`, and `approved_at`.

---

## 4. Step-by-Step Build Checklist
- [ ] Add migration for `approved_eval_report_id` and `approved_at` (`make migrate`).
- [ ] Implement `approve_workflow` in `services/workflows.py` checking: (1) latest eval exists for `current_version`, (2) `schema_errors == 0`, (3) `rubric_score >= 4.0`.
- [ ] Expose `POST /api/v1/workbench/workflows/{id}/approve` and update `contracts/openapi.json` (`make openapi`).
- [ ] Build the Eval Breakdown + Approve UI panel in `WorkbenchChat.tsx`.
- [ ] Write and run `tests/test_day_05.py`.

---

## 5. Success Criteria & Verification Tests
- [ ] Calling `/approve` with **no eval report** returns HTTP `400` (`"No evaluation report found"`).
- [ ] **Verification Test (Gate Rejection):** Attempt to approve a workflow with `rubric_score = 3.2` or `schema_errors = 1`; confirm HTTP `400` with exact `reasons` array and workflow `status` remains `DRAFT`.
- [ ] After passing eval (`schema_errors == 0`, `rubric_score >= 4.0`), `/approve` returns HTTP `200`, flips `status` to `APPROVED`, and records `approved_eval_report_id`.

---

## 6. My 15-Min Architect Notes & Day-End Learning Log
### Architect Notes (Fill Before Coding)
- Edge cases I want to watch:

### Day-End 3-Bullet Reflection (Fill After Verify)
- **What I built:**
- **What surprised me / broke:**
- **1 line for Day 21 RFC:**
