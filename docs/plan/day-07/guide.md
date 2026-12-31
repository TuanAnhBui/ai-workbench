# Day 7 Guide — Bounded Tool-Calling Agent Executor + SearXNG `web_search` (+ Drill 3)

## Day Objective
Execute `APPROVED` clinical workflows on newly uploaded note batches (`clinical_notes_batch2.csv`) through a bounded planner-executor loop (`max_steps=8`), declarative `StepCondition` (`if/else`) evaluation, 6 typed Approved Tools (including Hybrid RAG `search_docs`, self-hosted SearXNG `web_search`, and `json|csv|markdown` `format_report`), and a working `WorkflowRunner.tsx` page—completing your **Week 1 End-to-End Milestone**.

- **Time Budget:** 3 hours (Heavy Runtime Day)
- **Morning Study Bridge:**
  - **YouTube (15m):** Anthropic — *Building Effective Agents* & ByteByteGo — *RAG Architecture Explained*
  - **EPUB:** *AI Engineering Ch. 5–6: Prompt Engineering, RAG & Agents* + **Capstone Drill 3** (polyglot data models; RAG vs. stuffing 100-page PDFs; preventing tool-selection confusion and runaway agent loops).
- **Agent Spec File:** [agent-tasks.md](agent-tasks.md)

---

## Task Execution Map (Build Strictly in Order: `T1` → `T5`)

| Task | Owner | Time | What We Build / Do | Recommended Skills / Commands | Gate Before Next Task |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **T1** | **YOU (Manual)** | 20m | Verify baseline + SearXNG JSON API; author `fixtures/clinical_notes_batch2.csv`; sketch executor loop & `max_steps=8` guard | Manual runtime design + `/grill-me` | `batch2.csv` exists; SearXNG responds; notes filled below |
| **T2** | **AGENT** → **YOU Review** | 35m | 6 typed Approved Tools in `tools/builtin.py` (`parse_csv`, `search_docs`, SearXNG `web_search`, `calculate_totals`, `flag_violations`, multi-format `format_report`) | `workbench-task-runner`, `/plan` | `pytest tests/test_builtin_tools.py` green |
| **T3** | **AGENT** → **YOU Review** | 45m | `workflow_runs` migration, `ToolRetriever`, `evaluate_condition`, `WorkflowExecutor` (`max_steps=8` + `StepTimer`), `/run` & `/runs/{id}`, `test_day_07.py` | `workbench-task-runner`, `/plan`, `/compact` after | `make test` proves `DRAFT`/`PENDING_DEV_REVIEW` blocked & infinite loop halts at step 8 |
| **T4** | **AGENT** → **YOU Verify** | 30m | `WorkflowRunner.tsx` (pick Approved Workflow, upload `batch2.csv`, run, inspect structured output + tool trace) | `workbench-task-runner`, `modern-web-guidance`, `/browser` | `npm run build` green + full Week-1 browser flow works |
| **T5** | **YOU (Manual)** | 30m | Break, Audit (`workbench-adversarial-review`), Week-1 E2E browser walkthrough, reflect, commit & prep Week 2 split | `workbench-adversarial-review`, `/browser`, `psql` | 0 blockers; `day-07` pushed to `main` |

---

## Best-Practice & "Why" Notes
- **Separate Tools (`tools/builtin.py`) from the Executor (`services/executor.py`):** Clean Pydantic input/output tool contracts make Day 10 (immutable versioned `ToolRegistry` + HTTP/MCP adapters) and Day 16 (Docker sandboxed tools) drop-in extensions.
- **Self-Hosted `web_search` Behind `SearchProvider`:** Calls your local SearXNG JSON API (`SEARXNG_URL`) via `httpx.AsyncClient` with timeout—zero 3rd-party search API keys, mocked deterministically when `LLM_MOCK_MODE=true`.
- **Hard Execution Budget (`max_steps=8`):** Always cap agent loops deterministically (`MAX_STEPS_EXCEEDED`) so a confused LLM can never burn unbounded tokens.

---

## YOUR Manual Tasks & Review Gates

### Task T1 — Author `clinical_notes_batch2.csv` & Executor Sketch `[YOU — Manual · 20m]`
1. [ ] Confirm baseline (`make test` green for Days 1–6) and verify SearXNG responds:
   ```bash
   curl -s "http://localhost:8080/search?q=ibuprofen&format=json" | head -c 200 && echo ""
   ```
2. [ ] Create **`fixtures/clinical_notes_batch2.csv`** (10–15 new synthetic clinical notes for repeatable execution).
3. [ ] Fill in **My Design Decisions** below (how `StepCondition` handles missing nested fields, what `ToolRetriever` top-K returns, and exact error payload when `max_steps=8` triggers).

### Your Diff Review Gates & How to Communicate With the Coding Assistant

1. **During T1 (Manual Executor & `SearchProvider` Design):**
   - **Skill:** `grill-me` *(Matt Pocock)*
   - **What to say:** *"Use `grill-me` to challenge my Day 7 `WorkflowExecutor` design (`max_steps=8` loop guard, safe `StepCondition` evaluation without `eval()`, and `SearchProvider` abstraction for SearXNG `web_search`). Do NOT write code yet."*
2. **Triggering T2 (`Six Typed Approved Tools` + SearXNG `web_search`):**
   - **Skills:** `workbench-task-runner` + **`tdd`** *(Matt Pocock)*
   - **What to say:** *"Use `workbench-task-runner` and `tdd` to execute Task T2 from `docs/plan/day-07/agent-tasks.md`. Implement all 6 typed tools behind Pydantic schemas, with `web_search` calling `SEARXNG_URL` via `httpx.AsyncClient(timeout=5.0)` and deterministic mock in `LLM_MOCK_MODE=true`. Plan first and stop for my approval."*
   - **Your Manual Diff Review after T2:** Verify `web_search` uses bounded timeout + `SEARXNG_URL` from `config.py`, and `format_report` supports `json`, `csv`, and `markdown`.
3. **Triggering T3 (`Bounded WorkflowExecutor` + Run API):**
   - **Skills:** `workbench-task-runner` + `/plan` *(run `/compact` after T3 passes!)*
   - **What to say:** *"Use `workbench-task-runner` to execute Task T3 from `docs/plan/day-07/agent-tasks.md`. Enforce `APPROVED`-only runs (`400` for `DRAFT`/`PENDING_DEV_REVIEW`), zero `eval()` in `evaluate_condition`, Day 4 `StepTimer`, and hard `max_steps=8` halt with `MAX_STEPS_EXCEEDED`. Plan first and stop for my approval."*
   - **Your Manual Diff Review after T3:** Read `services/executor.py` carefully—verify no `eval()` exists and `max_steps=8` persists `status="FAILED"`.
4. **Triggering T4 (`WorkflowRunner.tsx` UI):**
   - **Skills:** `workbench-task-runner` + `modern-web-guidance` + `/browser`
   - **What to say:** *"Run `/compact` first, then use `workbench-task-runner` and `modern-web-guidance` to execute Task T4 from `docs/plan/day-07/agent-tasks.md`. Verify the full end-to-end Week 1 flow in `/browser`."*
5. **During T5 (Adversarial Audit + End-of-Week Architecture Review):**
   - **Skills:** `workbench-adversarial-review` + **`improve-codebase-architecture`** *(Matt Pocock — run at the end of Week 1!)*
   - **What to say (Audit):** *"Use `workbench-adversarial-review` on our Day 7 `git diff`."*
   - **What to say (Week-1 Architecture Check):** *"Use `improve-codebase-architecture` to inspect `services/workbench-api/src/workbench_api/` across Week 1 and recommend any high-ROI module boundary cleanups before we split Week 2 (`day-08`–`day-14`) into 2-file Spec-Driven tasks."*

### Task T5 — Week-1 End-to-End Walkthrough, Audit & Commit `[YOU — Manual · 30m]`
1. [ ] Run `make test` and Prompt 2 (`workbench-adversarial-review`) on `git diff`.
2. [ ] **Week-1 Milestone Walkthrough in Chrome (`http://localhost:5173`):**
   - Upload `clinical_sop_v1.txt` + `clinical_notes_batch1.csv` → Chat/Pack → Run Eval → SME Approve → Open `WorkflowRunner.tsx` → Upload `clinical_notes_batch2.csv` → Click **Run** → Inspect standardized output (`json`/`csv`/`markdown`) + tool call trace!
3. [ ] Fill in Reflection below, check off Day 7 in `docs/plan/README.md`, and commit:
   ```bash
   git add -A && git commit -m "day-07: bounded agent executor, 6 typed tools with SearXNG web_search & runner UI" && git push origin main
   ```
4. [ ] **Week 1 Wrap-Up:** Ask your assistant to expand Week 2 (`day-08` – `day-14`) into the exact same 2-file `guide.md` + `agent-tasks.md` format aligned to your live Week 1 codebase!

---

## My Design Decisions (T1) & Day-End Reflection
### My Design Decisions (T1)
- StepCondition edge-case behavior & ToolRetriever top-K:

### Day-End 3-Bullet Reflection (T5)
- **What I built:**
- **What surprised me / broke:**
- **1 line for Day 21 RFC:**
