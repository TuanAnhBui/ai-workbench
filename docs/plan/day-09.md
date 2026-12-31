# Day 9 — Trace Viewer & Finetuning-Readiness Classifier (+ Drill 4 + Midpoint Mock)

- **Time Budget:** 2 hours (15m Architect / 60m Build / 45m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** Visual explainer on *LoRA & QLoRA Finetuning*
  - **EPUB:** *AI Engineering Ch. 7: Finetuning* + **Capstone Drill 4** + **Midpoint Mock Design Review** (*The Packing & Retrieval Stress Test*).
- **Goal:** Build an admin analytics endpoint and table ranking Approved Workflows by run volume, success rate, cost, and p95 latency—flagging stable candidates ready for distillation/finetuning.
- **Best Practice & Placement Note:** Keep model token pricing in `config.py` (`MODEL_COSTS_PER_1K_TOKENS`), never hardcoded inside SQL or services.

> *Progressive Detail Note: Enrich exact SQL/payload details right after Day 7 based on your live codebase.*

## Exact Files to Create / Modify
- `services/workbench-api/src/workbench_api/config.py` — model pricing table.
- `services/workbench-api/src/workbench_api/schemas/admin.py` — `DistillationCandidateResponse`.
- `services/workbench-api/src/workbench_api/services/candidates.py` — aggregates `workflow_runs` + `step_metrics` per `workflow_version_id` and classifies `distillation_ready` (`run_count >= 25`, `success_rate >= 0.95`, high cost or p95 latency).
- `services/workbench-api/src/workbench_api/routers/admin.py` — `GET /api/v1/workbench/admin/candidates`.
- `apps/workbench-web/src/pages/AdminMetrics.tsx` — **Distillation Candidates** table.
- `services/workbench-api/tests/test_day_09.py`.

## Step-by-Step Execution Flow (YOU vs. Coding Assistant)
- **Phase 1 — [YOU — Manual, 15m]:** Run `make test`. Decide your exact distillation-readiness thresholds (`run_count >= 25`, `success_rate >= 0.95`, cost/p95 floor) and do the EPUB **Midpoint Mock Design Review** out loud. Fill in Architect Notes below.
- **Phase 2 — [CODING ASSISTANT — Plan & Build, 60m]:** Paste Template 2 (`day-09.md`) → approve Plan → assistant adds `MODEL_COSTS_PER_1K_TOKENS`, `services/candidates.py`, `GET /admin/candidates`, `AdminMetrics.tsx` table, and 50-run seeder in `test_day_09.py`. **[YOU — Review Diff]:** Inspect the SQL aggregation in `services/candidates.py` to confirm strict `tenant_id` scoping and accurate `success_rate` + `p95` math.
- **Phase 3 — [YOU — Break, Verify & Commit, 45m]:** Run `make test` (verify only Workflow A is flagged), hit `GET /api/v1/workbench/admin/candidates` via `curl` & check `AdminMetrics.tsx`, run Adversarial Review, fill 3-bullet reflection, and commit (`day-09: ...`).

## Success Criteria & Verification Test
- [ ] `GET /api/v1/workbench/admin/candidates` returns accurate `run_count`, `success_rate`, `avg_cost_usd`, and `p95_latency_ms`.
- [ ] **Verification Test (Classifier Precision):** Seed 50 runs across 3 workflows—(A) 35 runs, 97% success, high cost; (B) 10 runs, 100% success; (C) 30 runs, 60% success—assert **only Workflow A** is flagged `distillation_ready == True`.

## 15-Min Architect Notes & Day-End Reflection
- **Architect notes:**
- **Day-end 3 bullets:**
