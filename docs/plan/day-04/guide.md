# Day 4 Guide — Latency Percentiles & Observability

## Day Objective
By the end of Day 4, we will be able to see how fast our workbench actually feels to users—including the slowest 5% and 1% of runs—and prove firsthand why occasional slow steps hurt multi-step workflows far more than averages suggest.

- **Time Budget:** 2 hours
- **Morning Study Bridge:**
  - **YouTube (15m):** ByteByteGo — *Latency vs Throughput / System Design Fundamentals*
  - **EPUB:** *DDIA Ch. 1–2: Trade-Offs & Defining Nonfunctional Requirements* (Tail latency amplification, why averages lie, p50/p95/p99 SLOs).
- **Agent Spec File:** [agent-tasks.md](agent-tasks.md)

---

## Task Execution Map (Build Strictly in Order: `T1` → `T5`)

| Task | Owner | Time | What We Build / Do | Recommended Skills / Commands | Gate Before Next Task |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **T1** | **YOU (Manual)** | 15m | Verify baseline; compute DDIA tail-amplification math by hand; design `StepTimer` + metric fields | Manual math & SLO design | Design Decisions filled below |
| **T2** | **AGENT** → **YOU Review** | 30m | `step_metrics` migration, HTTP latency middleware (`X-Process-Time-Ms`), & `StepTimer` context manager | `workbench-task-runner`, `/plan` | `make migrate` + `StepTimer` unit test green |
| **T3** | **AGENT** → **YOU Review** | 30m | SQL `percentile_cont` endpoint (`GET /metrics/latency`) + tail-amplification test (`test_day_04.py`) | `workbench-task-runner`, `/plan` | `make test` proves `p50 < 400ms` vs `p95 > 3000ms` |
| **T4** | **AGENT** → **YOU Verify** | 20m | Add compact `p50 / p95 / p99` latency card to `AdminMetrics.tsx` | `workbench-task-runner`, `modern-web-guidance`, `/browser` | `npm run build` green + card renders live |
| **T5** | **YOU (Manual)** | 25m | Break, Audit (`workbench-adversarial-review`), inspect `curl -i`, record RFC numbers & commit | `workbench-adversarial-review`, `curl`, `psql` | 0 blockers; `day-04` pushed to `main` |

---

## Best-Practice & "Why" Notes
- **Compute Percentiles in Postgres (`percentile_cont`):** Never pull thousands of rows into Python memory to sort; let PostgreSQL compute `percentile_cont(ARRAY[0.5, 0.95, 0.99])` directly over `tenant_id`-filtered rows.
- **Reusable `StepTimer` Context Manager:** `async with StepTimer(...)` gives Days 6, 7, 14, and 18 consistent telemetry in 1 line.
- **Monotonic Clock (`time.perf_counter()`):** Always measure elapsed durations with a monotonic clock, never `datetime.utcnow() - start` (DDIA Ch. 9).

---

## YOUR Manual Tasks & Review Gates

### Task T1 — Tail-Latency Math & Telemetry Design `[YOU — Manual · 15m]`
1. [ ] Confirm baseline: `make test` passes Days 1–3.
2. [ ] Calculate by hand: if each step in a 5-step sequential workflow has a 10% chance of a 3,000ms delay, what fraction of end-to-end runs hit at least one slow step? ($1 - 0.9^5 = 40.95\%$!).
3. [ ] Fill in **My Design Decisions** below (target SLO thresholds for p50 vs. p95 on your clinical workbench).

### Your Diff Review Gates & How to Communicate With the Coding Assistant

1. **Triggering T2 (`step_metrics` + Latency Middleware + `StepTimer`):**
   - **Skills:** `workbench-task-runner` + `/plan`
   - **What to say:** *"Use `workbench-task-runner` to execute Task T2 from `docs/plan/day-04/agent-tasks.md`. Use `time.perf_counter()` (never `datetime.now()`) and guarantee `StepTimer` still logs `status='error'` when an exception is raised. Plan first and stop for my approval."*
   - **Your Manual Diff Review after T2:** Read `middleware/latency.py` and confirm exception paths still commit `status="error"` and re-raise cleanly.
2. **Triggering T3 (Postgres `percentile_cont` API + Tail-Latency Test):**
   - **Skills:** `workbench-task-runner` + `/plan`
   - **What to say:** *"Use `workbench-task-runner` to execute Task T3 from `docs/plan/day-04/agent-tasks.md`. Compute `p50`/`p95`/`p99` inside PostgreSQL using `percentile_cont` (do NOT fetch all rows into Python). Plan first and stop for my approval."*
   - **Your Manual Diff Review after T3:** Inspect the SQL query in `services/metrics.py`—verify `WHERE tenant_id = :tenant_id` and `percentile_cont` are real SQL.
3. **Triggering T4 (`AdminMetrics.tsx` Card):**
   - **Skills:** `workbench-task-runner` + `modern-web-guidance` + `/browser`
   - **What to say:** *"Use `workbench-task-runner` and `modern-web-guidance` to execute Task T4 from `docs/plan/day-04/agent-tasks.md` and verify the latency card in `/browser`."*
4. **During T5 (Adversarial Audit):**
   - **Skill:** `workbench-adversarial-review`
   - **What to say:** *"Use `workbench-adversarial-review` on our Day 4 `git diff`. Check that percentiles run in Postgres and `test_day_04.py` truly measures end-to-end 5-step tail latency."*

### Task T5 — Break, Audit, Verify & Commit `[YOU — Manual · 25m]`
1. [ ] Run `make test` and record the exact `p50` vs. `p95` amplification numbers from `test_day_04.py` for your Day 21 RFC.
2. [ ] Run Prompt 2 (`workbench-adversarial-review`) on `git diff`.
3. [ ] Verify live `X-Process-Time-Ms` header & response:
   ```bash
   curl -i -H "X-Tenant-Id: tenant_demo" "http://localhost:8000/api/v1/workbench/metrics/latency?window_minutes=60"
   ```
4. [ ] Fill in Reflection below, check off Day 4 in `docs/plan/README.md`, and commit:
   ```bash
   git add -A && git commit -m "day-04: latency middleware, StepTimer, and Postgres p50/p95/p99 metrics" && git push origin main
   ```

---

## My Design Decisions (T1) & Day-End Reflection
### My Design Decisions (T1)
- Target p50 / p95 / p99 SLOs for Clinical Workbench:
- Notes for the Coding Assistant:

### Day-End 3-Bullet Reflection (T5)
- **What I built:**
- **What surprised me / broke (record p50 vs p95 numbers):**
- **1 line for Day 21 RFC:**
