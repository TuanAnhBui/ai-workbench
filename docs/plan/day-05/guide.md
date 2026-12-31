# Day 5 Guide — Pre-Approval Eval Gate & SME-First Approval (+ Drill 2)

## Day Objective
Enforce the **SME-First Approval State Machine** on `POST /api/v1/workbench/workflows/{id}/approve`: require `role` in `sme|admin` AND a passing immutable `EvalReport` (`schema_errors == 0`, `rubric_score >= 4.0`), transitioning to **`APPROVED`** immediately when all tools are approved or **`PENDING_DEV_REVIEW`** (queuing `ToolReviewRequest`s for developers) when any unapproved/missing tool is referenced.

- **Time Budget:** 2 hours
- **Morning Study Bridge:**
  - **YouTube (15m):** Hamel Husain / Eugene Yan — *LLM Evals in Practice*
  - **EPUB:** *AI Engineering Ch. 4: Evaluate AI Systems* + **Capstone Drill 2** (why mean latency hides pain; silent HTTP-200 business failures; automated quality gates before approval).
- **Agent Spec File:** [agent-tasks.md](agent-tasks.md)

---

## Task Execution Map (Build Strictly in Order: `T1` → `T5`)

| Task | Owner | Time | What We Build / Do | Recommended Skills / Commands | Gate Before Next Task |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **T1** | **YOU (Manual)** | 15m | Verify baseline; draw the 4-case SME-First state machine & error matrix | Manual state-machine design + `/grill-me` | State table filled below |
| **T2** | **AGENT** → **YOU Review** | 35m | Migration (`approved_eval_report_id`, `sme_approved_by`, `tool_review_requests`) + `sme_approve_workflow` + `/approve` + `test_day_05.py` | `workbench-task-runner`, `/plan` | `make test` proves `403`, `400`, `APPROVED`, & `PENDING_DEV_REVIEW` |
| **T3** | **AGENT** → **YOU Verify** | 25m | Eval Breakdown panel + **"Run Eval"** & **"SME Approve"** buttons + status badges in `WorkbenchChat.tsx` | `workbench-task-runner`, `modern-web-guidance`, `/browser` | `npm run build` green + live UI shows pass/fail breakdown |
| **T4** | **YOU (Manual)** | 30m | Break, Audit (`workbench-adversarial-review`), run Week-1 Friday Demo, reflect & commit | `workbench-adversarial-review`, `curl`, `psql` | 0 blockers; `day-05` pushed to `main` |

---

## Best-Practice & "Why" Notes
- **SME-First → Developer-Second:** Lead Clinical SMEs validate clinical steps *first* so developers never waste time reviewing tools for rejected workflows. Workflows with unapproved tools stop safely at `PENDING_DEV_REVIEW` (non-runnable in prod) until Day 16 developer promotion.
- **Server-Side Gate Only:** Never rely on hiding UI buttons; enforce both role (`sme|admin`) and Eval Gate in `services/workflows.py`.
- **Week-1 Friday Stakeholder Checkpoint:** Today completes your first end-to-end demoable authoring slice (`Upload SOP / Chat → Pack → Eval → SME Approve`) + clean `contracts/openapi.json`!

---

## YOUR Manual Tasks & Review Gates

### Task T1 — SME-First State Machine Design `[YOU — Manual · 15m]`
1. [ ] Confirm baseline: `make test` passes Days 1–4.
2. [ ] Fill in **My Design Decisions** below covering all 4 paths:
   - `role="user"` → `403 Forbidden`
   - No eval or failing eval (`schema_errors > 0` or `rubric_score < 4.0`) → `400 Bad Request` with `reasons[]`
   - Passing eval + 0 missing/unapproved tools → `200`, `status="APPROVED"`
   - Passing eval + >=1 missing/unapproved tools → `200`, `status="PENDING_DEV_REVIEW"` + `ToolReviewRequest` rows created

### Your Diff Review Gate (High-Touch Day!)
- **After T2:** Read **every line** of `services/workflows.py::sme_approve_workflow()`. Confirm a `DRAFT` workflow can **never** jump to `APPROVED` if `schema_errors > 0`, `rubric_score < 4.0`, or `missing_tools` is non-empty.

### Task T4 — Break, Audit, Friday Demo & Commit `[YOU — Manual · 30m]`
1. [ ] Run `make test` and Prompt 2 (`workbench-adversarial-review`) on `git diff`.
2. [ ] Manually test role + gate rejection via `curl` (`X-User-Role: user` → `403`; failing eval as `X-User-Role: sme` → `400`; passing eval with `dosage_unit_normalizer` → `PENDING_DEV_REVIEW`).
3. [ ] Run a 2-minute live walkthrough in `apps/workbench-web/` (Upload `clinical_sop_v1.txt` → Pack → Run Eval → Inspect Breakdown → SME Approve).
4. [ ] Fill in Reflection below, check off Day 5 in `docs/plan/README.md`, and commit:
   ```bash
   git add -A && git commit -m "day-05: pre-approval eval gate and SME-first workflow approval state machine" && git push origin main
   ```

---

## My Design Decisions (T1) & Day-End Reflection
### My Design Decisions (T1)
- Exact rejection payloads & edge cases (e.g. re-approving an already `APPROVED` workflow):

### Day-End 3-Bullet Reflection (T4)
- **What I built:**
- **What surprised me / broke:**
- **1 line for Day 21 RFC:**
