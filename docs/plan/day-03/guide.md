# Day 3 Guide — Eval Harness Foundation (+ Capstone Drill 1)

## Day Objective
Build a reusable evaluation engine (`DeterministicEvaluator` + `LLMJudgeEvaluator` + `EvalRunner`) that runs any `DRAFT` clinical workflow against 3 synthetic test cases and persists an immutable `EvalReport` proving deterministic failures cannot slip through.

- **Time Budget:** 2 hours
- **Morning Study Bridge:**
  - **YouTube (15m):** Chip Huyen — *The Pragmatic Engineer interview on AI Engineering*
  - **EPUB:** *AI Engineering Ch. 3: Evaluation Methodology* + **Capstone Drill 1** (splitting deterministic vs. LLM steps; testing probabilistic skills before approval; risks of packing raw chat history).
- **Agent Spec File:** [agent-tasks.md](agent-tasks.md)

---

## Task Execution Map (Build Strictly in Order: `T1` → `T4`)

| Task | Owner | Time | What We Build / Do | Recommended Skills / Commands | Gate Before Next Task |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **T1** | **YOU (Manual)** | 15m | Verify baseline; author `fixtures/eval_cases.json` (3 synthetic clinical test cases) & judge rubric | Manual eval design + `/grill-me` | `fixtures/eval_cases.json` valid JSON; rubric filled below |
| **T2** | **AGENT** → **YOU Review** | 30m | `eval_reports` migration + pure `DeterministicEvaluator` & `LLMJudgeEvaluator` in `services/evals.py` | `workbench-task-runner`, `/plan` | Unit tests prove intentional break fails deterministically |
| **T3** | **AGENT** → **YOU Review** | 30m | `EvalRunner` + `POST /workflows/{id}/eval` & `GET /workflows/{id}/evals` + `test_day_03.py` | `workbench-task-runner`, `/plan` | `make test` + `make openapi` green |
| **T4** | **YOU (Manual)** | 30m | Break, Audit (`workbench-adversarial-review`), inspect `eval_reports` in `psql`, reflect & commit | `workbench-adversarial-review`, `psql`, `curl` | 0 blockers; `day-03` pushed to `main` |

---

## Best-Practice & "Why" Notes
- **Deterministic Checks First, LLM Judge Second:** JSON Schema validity, non-empty `evidence_quote`, and numeric invariants (`severe_adverse_events <= total_notes`, `dosage_mg >= 0`) are fast, free, and 100% reproducible. Reserve the LLM judge for subjective SOP faithfulness.
- **Immutable `EvalReport` Rows:** Never mutate old eval reports; Day 5's SME Approval Gate will pin `approved_eval_report_id` to an exact snapshot.
- **Zero FastAPI Imports in `services/evals.py`:** Keeps the exact same runner callable from CI/CD or nightly batch jobs later.

---

## YOUR Manual Tasks & Review Gates

### Task T1 — Author Canonical Eval Fixtures & Rubric `[YOU — Manual · 15m]`
1. [ ] Confirm baseline: `make test` passes Days 1–2.
2. [ ] Create **`fixtures/eval_cases.json`** with 3 synthetic clinical cases (e.g., `case_01_high_dosage`, `case_02_severe_adverse_event`, `case_03_clean_note`) specifying input notes + expected deterministic bounds (`total_notes`, `min_adverse_events`, required keys).
3. [ ] Fill in **My Design Decisions** below (exact 1–5 rubric anchors and what deliberate break you will test in `test_day_03.py`).

### Your Diff Review Gates
- **After T2:** Read `services/evals.py` — confirm `DeterministicEvaluator` actually invokes `jsonschema.validate` + numeric bounds (never a stub returning `True`), and `LLMJudgeEvaluator` returns structured `{score, rationale, violations}` via `llm/client.py`.
- **After T3:** Confirm `eval_reports` rows are append-only, tenant-scoped, and `POST /eval` never mutates `workflows.status`.

### Task T4 — Break, Audit, Verify & Commit `[YOU — Manual · 30m]`
1. [ ] Run `make test` and Prompt 2 (`workbench-adversarial-review`) on `git diff`.
2. [ ] Trigger `POST /api/v1/workbench/workflows/{id}/eval` in Swagger (`/docs`) and inspect Postgres:
   ```bash
   docker exec -it workbench-postgres psql -U workbench -d workbench -c "SELECT id, schema_errors, rubric_score, passed FROM eval_reports ORDER BY created_at DESC LIMIT 5;"
   ```
3. [ ] Fill in Reflection below, check off Day 3 in `docs/plan/README.md`, and commit:
   ```bash
   git add -A && git commit -m "day-03: deterministic + LLM-judge eval harness and immutable eval reports" && git push origin main
   ```

---

## My Design Decisions (T1) & Day-End Reflection
### My Design Decisions (T1)
- Deterministic invariants to enforce:
- 1–5 LLM judge rubric anchors:

### Day-End 3-Bullet Reflection (T4)
- **What I built:**
- **What surprised me / broke:**
- **1 line for Day 21 RFC:**
