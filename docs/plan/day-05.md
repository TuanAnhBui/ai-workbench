# Day 5 — Pre-Approval Eval Gate & SME-First Approval (+ Capstone Drill 2)

- **Time Budget:** 2 hours (15m Architect / 60m Build / 45m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** Hamel Husain / Eugene Yan — *LLM Evals in Practice*
  - **EPUB:** *AI Engineering Ch. 4: Evaluate AI Systems* + **Capstone Drill 2** (why mean latency hides pain; silent HTTP-200 business failures; automated quality gates before approval).
- **Goal:** Enforce the **SME-First Approval Gate** on `POST /api/v1/workbench/workflows/{id}/approve`: require `role == "sme"` (or `admin`) + a passing immutable `EvalReport` (`schema_errors == 0` and `rubric_score >= 4.0`), transitioning to **`APPROVED`** immediately if all referenced tools are already approved, OR to **`PENDING_DEV_REVIEW`** (auto-queuing developer review requests) if any drafted/unapproved tool is referenced.

---

## 1. Best Practices & "Why" Notes
- **Why SME-First → Developer-Second:** Lead Clinical SMEs validate clinical utility and steps *before* developers spend engineering time reviewing custom tools. At the same time, `PENDING_DEV_REVIEW` workflows **cannot run in production** until a developer promotes every referenced unapproved tool (Day 16)—giving you both zero wasted developer effort and 100% production safety.
- **Server-Side Gate Only:** Enforce both the `sme` role check and the Eval Gate inside `services/workflows.py` so any caller (UI, CLI, API) gets the same guarantee.
- **Pin Exact `approved_eval_report_id` & `sme_approved_by`:** Link `workflow_versions` directly to the passing `EvalReport` and approving SME user ID for clinical auditability.
- **Friday Week-1 Demo Checkpoint:** After today, you have your first demoable internal slice (`Upload Clinical SOP / Chat → Pack → Eval → SME Approve`) + clean `contracts/openapi.json` to share with your frontend team!

---

## 2. Exact Files to Create / Modify
- `services/workbench-api/src/workbench_api/db/models.py` + Alembic migration — add `approved_eval_report_id (UUID FK NULL)`, `sme_approved_by (TEXT NULL)`, `sme_approved_at (TIMESTAMPTZ NULL)` to `workflow_versions`, and `ToolReviewRequest(id, tenant_id, workflow_id, workflow_version_id, tool_name, status, requested_by_sme, reviewed_by_dev, created_at)` table.
- `services/workbench-api/src/workbench_api/services/workflows.py` — `sme_approve_workflow(session, identity, workflow_id)` gate + state machine (`DRAFT` → `APPROVED` if all tools approved, else `DRAFT` → `PENDING_DEV_REVIEW` + create `ToolReviewRequest` rows).
- `services/workbench-api/src/workbench_api/routers/workflows.py` — `POST /api/v1/workbench/workflows/{workflow_id}/approve` (requires `sme` or `admin`).
- `apps/workbench-web/src/pages/WorkbenchChat.tsx` — Add **"Run Eval"** + **"SME Approve Workflow"** buttons, pass/fail breakdown panel, and `PENDING_DEV_REVIEW` vs. `APPROVED` status badge.
- `services/workbench-api/tests/test_day_05.py`.

---

## 3. Concrete Data & API Contracts

### Approval Gate Responses
- **Wrong Role (`403 Forbidden`):** Plain `user` attempting to call `/approve` is rejected (`Only Lead SME or Admin can approve workflows`).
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
- **Passing Eval (`200 OK`):**
  - All tools already `APPROVED` → returns `status: "APPROVED"`, `sme_approved_by`, `approved_eval_report_id`.
  - Contains `missing_tools` / `UNAPPROVED` tools → returns `status: "PENDING_DEV_REVIEW"` + `dev_review_requests: [...]` dispatched to developers.

---

## 4. Step-by-Step Build Checklist
- [ ] Add migration for `approved_eval_report_id`, `sme_approved_by`, `sme_approved_at`, and `tool_review_requests` (`make migrate`).
- [ ] Implement `sme_approve_workflow` in `services/workflows.py` checking role (`sme|admin`), eval gate (`schema_errors == 0`, `rubric_score >= 4.0`), and tool-approval branching (`APPROVED` vs `PENDING_DEV_REVIEW`).
- [ ] Expose `POST /api/v1/workbench/workflows/{id}/approve` and update `contracts/openapi.json` (`make openapi`).
- [ ] Build the Eval Breakdown + SME Approve UI panel in `WorkbenchChat.tsx`.
- [ ] Write and run `tests/test_day_05.py`.

---

## 5. Success Criteria & Verification Tests
- [ ] Calling `/approve` as `role="user"` returns HTTP `403 Forbidden`; calling as `sme` with no eval report returns HTTP `400`.
- [ ] **Verification Test 1 (Eval Gate Rejection):** Attempt to SME-approve a workflow with `rubric_score = 3.2` or `schema_errors = 1`; confirm HTTP `400` with exact `reasons` array and status remains `DRAFT`.
- [ ] **Verification Test 2 (SME-First Branching):**
  - Passing workflow using only existing approved tools transitions `DRAFT` → `APPROVED`.
  - Passing workflow referencing an unapproved/missing tool transitions `DRAFT` → `PENDING_DEV_REVIEW` and creates a `ToolReviewRequest` for developers.

---

## 6. My 15-Min Architect Notes & Day-End Learning Log
### Architect Notes (Fill Before Coding)
- Edge cases I want to watch:

### Day-End 3-Bullet Reflection (Fill After Verify)
- **What I built:**
- **What surprised me / broke:**
- **1 line for Day 21 RFC:**
