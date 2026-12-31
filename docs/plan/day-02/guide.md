# Day 2 Guide — Dual Packer: Chat-to-Workflow & SOP-to-Workflow (`from-sop`)

## Day Objective
Compile **either** a multi-turn clinical chat (`/sessions/{id}/pack`) **or** a single uploaded SOP file (`/workflows/from-sop`) into a strictly validated, versioned `WorkflowSpec` JSON (`DRAFT`) with `slug`, `input_schema`/`output_schema`, declarative `if/else` conditions, `human_review` steps, and `matched_tools`/`missing_tools` gap analysis.

- **Time Budget:** 2 hours
- **Morning Study Bridge:**
  - **YouTube (15m):** 3Blue1Brown — *But what is a GPT? Visual intro to transformers*
  - **EPUB:** *AI Engineering Ch. 2: Understanding Foundation Models* (Sampling, temperature, structured outputs, why probabilistic generation must be constrained into deterministic contracts).
- **Agent Spec File:** [agent-tasks.md](agent-tasks.md)

---

## Task Execution Map (Build Strictly in Order: `T1` → `T5`)

| Task | Owner | Time | What We Build / Do | Recommended Skills / Commands | Gate Before Next Task |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **T1** | **YOU (Manual)** | 15m | Verify Day 1 baseline; design `WorkflowSpec` schema, contradiction rule & `StepCondition` ops | Manual schema design + `/grill-me` | Design Decisions filled below |
| **T2** | **AGENT** → **YOU Review** | 25m | `WorkflowSpec` Pydantic schemas + `workflows`/`workflow_versions` migration + JSON Schema export | `workbench-task-runner`, `/plan` | `make migrate` + schema unit tests green |
| **T3** | **AGENT** → **YOU Review** | 35m | Dual `PackerService` (`pack_from_session` + `pack_from_sop`) + `/workflows` routes + `test_day_02.py` | `workbench-task-runner`, `/plan` | `make test` (contradiction + `from-sop` + `by-slug`) green |
| **T4** | **AGENT** → **YOU Verify** | 20m | Add **"Pack into Workflow"** & **"Upload SOP"** buttons + step/gap preview to `WorkbenchChat.tsx` | `workbench-task-runner`, `modern-web-guidance`, `/browser` | `npm run build` green + UI renders packed steps |
| **T5** | **YOU (Manual)** | 25m | Break, Audit (`workbench-adversarial-review`), inspect `JSONB` in `psql`, reflect & commit | `workbench-adversarial-review`, `psql`, `curl` | 0 blockers; `day-02` pushed to `main` |

---

## Best-Practice & "Why" Notes
- **Dual Entry Point, One `PackerService`:** Clinical specialists can either *teach via chat* or *drop a single SOP* (`from-sop`) and get a structured workflow in 60 seconds.
- **Tool-Gap Detection (`matched_tools` vs. `missing_tools`):** Feeding existing tool names into the packer lets it reuse approved tools first and explicitly surface missing tools (e.g., `dosage_unit_normalizer`) for Day 16.
- **Dedicated Frontend Pages (`/workflows/:slug`):** `slug` + `input_schema` + `output_schema` + `ui_config` let your frontend team auto-render a dedicated app page per Approved Workflow.
- **Zero `eval()` for `if/else`:** Typed `StepCondition(field, op, value)` is serializable, auditable, and 100% safe.

---

## YOUR Manual Tasks & Review Gates

### Task T1 — Baseline & Contract Design `[YOU — Manual · 15m]`
1. [ ] Confirm baseline: `make test` passes Day 1.
2. [ ] Fill in **My Design Decisions** below:
   - Exact required fields in `WorkflowSpec` and allowed `StepCondition.op` values (`eq|neq|gt|gte|lt|lte|contains`).
   - Exact 10-turn contradictory chat rule you will prove (turn 2 sets high-dose flag at `250mg`; turn 7 overrides it to `500mg`).
   - What status code returns if LLM still produces invalid JSON after 2 retries (`422 Unprocessable Entity`).

### Your Diff Review Gates & How to Communicate With the Coding Assistant (High-Touch Day!)

1. **During T1 (Manual Schema Design):**
   - **Skill:** `grill-me` *(Matt Pocock)*
   - **What to say:** *"Use `grill-me` to challenge my Day 2 `WorkflowSpec` design (`StepCondition` operators, contradiction resolution, duplicate `slug` handling). Do NOT write code yet."*
2. **Triggering T2 (`WorkflowSpec` Schemas & Validators):**
   - **Skills:** `workbench-task-runner` + **`tdd`** *(Matt Pocock — ideal for pure Pydantic validator rules!)*
   - **What to say:** *"Use `workbench-task-runner` and `tdd` to execute Task T2 from `docs/plan/day-02/agent-tasks.md`. Write failing validator tests first (empty steps, duplicate `step_id`, bad `slug`), then implement `schemas/workflow.py` and the migration. Plan first and stop for my approval."*
   - **Your Manual Diff Review after T2:** Inspect `schemas/workflow.py` validators and `UNIQUE(tenant_id, slug)` in the migration.
3. **Triggering T3 (`Dual PackerService` + Routes):**
   - **Skills:** `workbench-task-runner` + `/plan`
   - **What to say:** *"Use `workbench-task-runner` to execute Task T3 from `docs/plan/day-02/agent-tasks.md`. Enforce `temperature=0`, max-2 Pydantic validation retry loop, latest-turn contradiction resolution, and `matched_tools`/`missing_tools` detection. Plan first and stop for my approval."*
   - **Your Manual Diff Review after T3:** Read **every line** of `services/packer.py`—push back if the agent skips validation retries or fakes the contradiction test.
4. **Triggering T4 (`Pack` & `Upload SOP` UI):**
   - **Skills:** `workbench-task-runner` + `modern-web-guidance` + `/browser`
   - **What to say:** *"Use `workbench-task-runner` and `modern-web-guidance` to execute Task T4 from `docs/plan/day-02/agent-tasks.md` and verify step/gap rendering in `/browser`."*
5. **During T5 (Adversarial Audit):**
   - **Skill:** `workbench-adversarial-review`
   - **What to say:** *"Use `workbench-adversarial-review` on our Day 2 `git diff`. Specifically check `services/packer.py` for prompt/retry flaws and missing `tenant_id` filters."*

### Task T5 — Break, Audit, Verify & Commit `[YOU — Manual · 25m]`
1. [ ] Run `make test` and Prompt 2 (`workbench-adversarial-review`) on `git diff`.
2. [ ] Manually upload `fixtures/clinical_sop_v1.txt` via Swagger (`POST /api/v1/workbench/workflows/from-sop`), then verify `GET /api/v1/workbench/workflows/by-slug/{slug}` and Postgres:
   ```bash
   docker exec -it workbench-postgres psql -U workbench -d workbench -c "SELECT slug, status, current_version FROM workflows;"
   ```
3. [ ] Verify UI renders color-coded `deterministic` / `llm` / `human_review` steps and `missing_tools` badges.
4. [ ] Fill in Reflection below, check off Day 2 in `docs/plan/README.md`, and commit:
   ```bash
   git add -A && git commit -m "day-02: dual chat & SOP-to-workflow packer with tool-gap detection" && git push origin main
   ```

---

## My Design Decisions (T1) & Day-End Reflection
### My Design Decisions (T1)
- Contradiction rule & edge cases:
- Slug naming & duplicate slug behavior:

### Day-End 3-Bullet Reflection (T5)
- **What I built:**
- **What surprised me / broke:**
- **1 line for Day 21 RFC:**
