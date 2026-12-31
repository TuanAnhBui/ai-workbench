# Day 5 — Coding Assistant Task Specs

> **Trigger one task at a time:**
> ```text
> Use the `workbench-task-runner` skill to execute Task T<N> from `docs/plan/day-05/agent-tasks.md`.
> Read `AGENTS.md` and my Design Decisions in `docs/plan/day-05/guide.md` first.
> Plan first and stop for my approval before editing any files.
> ```

---

## Task T2 — SME-First Approval Gate, `tool_review_requests` & `/approve` API
- **Owner:** Coding Assistant (Review Gate: You — High-Touch!)
- **Estimated Time:** 35 min
- **Recommended Skills:** `workbench-task-runner`, `/plan`

### 1. Objective
Protect production workflows with an SME-first quality gate: only a Lead SME (or admin) can approve a draft after it passes automated tests, immediately activating it if all tools are already approved—or queuing a developer tool-review request if any custom tool is still unapproved.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `services/workbench-api/src/workbench_api/db/models.py` (add `approved_eval_report_id`, `sme_approved_by`, `sme_approved_at` to `WorkflowVersion`; add `ToolReviewRequest` table)
  - `services/workbench-api/alembic/versions/...` (migration)
  - `services/workbench-api/src/workbench_api/schemas/workflow.py` (add `ToolReviewRequestResponse`, `ApprovalResponse`)
  - `services/workbench-api/src/workbench_api/services/workflows.py` (`sme_approve_workflow`)
  - `services/workbench-api/src/workbench_api/routers/workflows.py` (`POST /api/v1/workbench/workflows/{workflow_id}/approve`)
  - `services/workbench-api/tests/test_day_05.py`
- **Out of Scope:** Developer tool promotion (Day 16), Frontend (`T3`).

### 3. Non-Negotiable Constraints
- Enforce `identity.role in ("sme", "admin")` → otherwise HTTP `403 Forbidden`.
- Look up the latest `EvalReport` for `workflow.current_version` scoped by `identity.tenant_id`.
- Reject with HTTP `400` and structured `{"code": "EVAL_GATE_FAILED", "reasons": [...]}` if no eval exists, `schema_errors > 0`, or `rubric_score < 4.0`.
- If `spec_json.missing_tools` is non-empty (or any referenced tool is unapproved), set `workflow.status = "PENDING_DEV_REVIEW"` and insert a `ToolReviewRequest(status="PENDING")` row per missing/unapproved tool in the same DB transaction; otherwise set `workflow.status = "APPROVED"`.

### 4. Concrete Contracts
- Table `tool_review_requests`: `id (UUID PK)`, `tenant_id (NOT NULL IDX)`, `workflow_id (UUID FK)`, `workflow_version_id (UUID FK)`, `tool_name (TEXT)`, `status (TEXT: PENDING|APPROVED|REJECTED)`, `requested_by_sme (TEXT)`, `reviewed_by_dev (TEXT NULL)`, `created_at (TIMESTAMPTZ)`.
- Endpoint: `POST /api/v1/workbench/workflows/{workflow_id}/approve` → `200 ApprovalResponse` | `400` | `403` | `404`.

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  make migrate
  make test
  make openapi
  ```
- **Pass Criteria:**
  - [ ] `role="user"` calling `/approve` returns `403`.
  - [ ] `sme` calling `/approve` with no eval or failing eval (`rubric_score=3.2` or `schema_errors=1`) returns `400` with actionable `reasons` and status stays `DRAFT`.
  - [ ] Passing eval with 0 missing tools transitions `DRAFT` → `APPROVED` and records `approved_eval_report_id` + `sme_approved_by`.
  - [ ] Passing eval with `missing_tools: ["dosage_unit_normalizer"]` transitions `DRAFT` → `PENDING_DEV_REVIEW` and persists a `PENDING` `ToolReviewRequest` row.

---

## Task T3 — Eval Breakdown & SME Approve UI Panel
- **Owner:** Coding Assistant (Verify Gate: You + `/browser`)
- **Estimated Time:** 25 min
- **Recommended Skills:** `workbench-task-runner`, `modern-web-guidance`, `/browser`

### 1. Objective
Let users run automated tests, inspect a clear pass/fail breakdown, and let a Lead SME approve a draft workflow right from the browser—clearly showing why an approval succeeded or was blocked.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `apps/workbench-web/src/api/client.ts` (add `runEval`, `approveWorkflow`, role header setter)
  - `apps/workbench-web/src/pages/WorkbenchChat.tsx`
- **Out of Scope:** Backend Python files.

### 3. Non-Negotiable Constraints
- Follow `modern-web-guidance`; surface exact server `400`/`403` `reasons` cleanly so SMEs see *why* approval was blocked.

### 4. Concrete Contracts
- Consumes `POST /workflows/{id}/eval` and `POST /workflows/{id}/approve`.

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  cd apps/workbench-web && npm run build
  ```
- **Pass Criteria:**
  - [ ] `npm run build` succeeds with 0 TS errors.
  - [ ] Live UI displays `DRAFT` → Eval Breakdown → `PENDING_DEV_REVIEW` / `APPROVED` badge cleanly.
