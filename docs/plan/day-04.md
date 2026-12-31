# Day 4 — Latency Percentiles & Observability

- **Time Budget:** 2 hours (15m Architect / 60m Build / 45m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** ByteByteGo — *Latency vs Throughput / System Design Fundamentals*
  - **EPUB:** *DDIA Ch. 1–2: Trade-Offs & Defining Nonfunctional Requirements* (Tail latency amplification, why averages lie, p50/p95/p99 SLOs).
- **Goal:** Instrument every HTTP request and workflow step with structured latency + token telemetry, and expose real `p50 / p95 / p99` aggregates via PostgreSQL.

---

## 1. Best Practices & "Why" Notes
- **Compute Percentiles in Postgres (`percentile_cont`):** Never `SELECT *` all metric rows into Python to compute percentiles—push `percentile_cont(ARRAY[0.5, 0.95, 0.99]) WITHIN GROUP (ORDER BY duration_ms)` into SQL.
- **Reusable `StepTimer` Context Manager:** Providing `async with StepTimer(run_id=..., step_index=..., step_name=...) as timer:` lets Days 6, 7, 14, and 18 automatically log uniform step metrics in 1 line.
- **Use `time.perf_counter()` / `time.monotonic()`:** Always measure durations with a monotonic clock, never `datetime.utcnow() - start` (previewing DDIA Ch. 9).

---

## 2. Exact Files to Create / Modify
- `services/workbench-api/src/workbench_api/db/models.py` + Alembic migration — `StepMetric`.
- `services/workbench-api/src/workbench_api/middleware/latency.py` — HTTP timing middleware (adds `X-Process-Time-Ms` header) + `StepTimer` async context manager.
- `services/workbench-api/src/workbench_api/schemas/metrics.py` — `LatencyPercentilesResponse`.
- `services/workbench-api/src/workbench_api/routers/metrics.py` — `GET /api/v1/workbench/metrics/latency`.
- `apps/workbench-web/src/pages/AdminMetrics.tsx` — Compact `p50 / p95 / p99` latency card.
- `services/workbench-api/tests/test_day_04.py`.

---

## 3. Concrete Data & API Contracts

### Database Table (`step_metrics`)
`id (UUID PK)`, `tenant_id (TEXT NOT NULL IDX)`, `run_id (UUID IDX)`, `workflow_version_id (UUID NULL)`, `step_index (INT)`, `step_name (TEXT)`, `duration_ms (FLOAT)`, `input_tokens (INT DEFAULT 0)`, `output_tokens (INT DEFAULT 0)`, `status (TEXT: ok|error)`, `created_at (TIMESTAMPTZ IDX)`

### Endpoint
- `GET /api/v1/workbench/metrics/latency?window_minutes=60` → `200 OK`:
```json
{
  "window_minutes": 60,
  "run_count": 30,
  "end_to_end_ms": {"mean": 540.2, "p50": 255.0, "p95": 3210.4, "p99": 3280.1},
  "by_step": [
    {"step_name": "parse_csv", "p50": 48.0, "p95": 54.0},
    {"step_name": "search_docs", "p50": 52.0, "p95": 3050.0}
  ]
}
```

---

## 4. Step-by-Step Execution Flow (YOU vs. Coding Assistant)

### Phase 1 — YOU (Manual, NO AI) · 15 min
1. [ ] Verify baseline (`make test` green for Days 1–3).
2. [ ] Fill in Section 6 (**15-Min Architect Notes**) below:
   - Calculate by hand (DDIA Ch. 2 math): if 1 step has a 10% chance of a 3,000ms tail delay, what is the probability a 5-step sequential workflow hits at least one slow step? ($1 - 0.9^5 \approx 41\%$!).
   - Sketch how `StepTimer` captures `duration_ms` via `time.perf_counter()` + token counts and writes `step_metrics`.

### Phase 2 — CODING ASSISTANT Jumps In (You Steer & Review) · 60 min
1. [ ] **Step 2A — Plan Only Prompt:**
   > *"We are building Day 4. Read `AGENTS.md`, `docs/ARCHITECTURE.md`, and `docs/plan/day-04.md` (including my Section 6 Architect Notes). Phase 1 (Plan Only): propose `step_metrics` migration, `middleware/latency.py` + `StepTimer`, SQL `percentile_cont` query in `routers/metrics.py`, `AdminMetrics.tsx` card, and `test_day_04.py` tail-latency amplification test. Wait for my approval."*
2. [ ] **Step 2B — [YOU] Approve Plan:** Confirm percentiles are computed in PostgreSQL (`percentile_cont`), **not** loaded into Python memory, and durations use `time.perf_counter()`.
3. [ ] **Step 2C — [CODING ASSISTANT] Implements:** Adds migration, `middleware/latency.py`, `schemas/metrics.py`, `routers/metrics.py`, `AdminMetrics.tsx`, and `tests/test_day_04.py`; runs `make migrate && make test && make openapi`.
4. [ ] **Step 2D — [YOU] Manual Diff Review:** Inspect the SQL query in `routers/metrics.py` (or `services/metrics.py`)—verify `WHERE tenant_id = :tenant_id` and `percentile_cont(ARRAY[0.5, 0.95, 0.99])` are correct.

### Phase 3 — YOU Lead Break, Verify & Commit · 45 min
1. [ ] Run `make test` and inspect the actual `p50` vs. `p95` numbers printed by the tail-latency amplification test (`p50 < 400ms` vs. `p95 > 3000ms`).
2. [ ] Hit the live endpoint yourself and check `X-Process-Time-Ms` header:
   ```bash
   curl -i -H "X-Tenant-Id: tenant_demo" "http://localhost:8000/api/v1/workbench/metrics/latency?window_minutes=60"
   ```
3. [ ] Open `AdminMetrics.tsx` in the browser and verify `p50 / p95 / p99` render cleanly.
4. [ ] Fill in Section 6 Reflection (save the exact p50 vs. p95 spike numbers for your Day 21 RFC!), check off Day 4 in `docs/plan/README.md`, and commit:
   ```bash
   git add -A && git commit -m "day-04: latency middleware, StepTimer, and Postgres p50/p95/p99 metrics" && git push origin main
   ```

---

## 5. Success Criteria & Verification Tests
- [ ] Every HTTP response carries `X-Process-Time-Ms`; instrumented steps persist `duration_ms`, `input_tokens`, `output_tokens`, and `status`.
- [ ] **Verification Test (Tail Latency Amplification):** Simulate 30 runs of a 5-step workflow (~50ms/step) where 10% of tool calls inject a 3,000ms delay; assert `end_to_end_ms.p50 < 400` while `end_to_end_ms.p95 > 3000` (proving DDIA Ch. 2 tail amplification).
- [ ] **Manual Check:**
  ```bash
  curl -s -H "X-Tenant-Id: tenant_demo" "http://localhost:8000/api/v1/workbench/metrics/latency?window_minutes=60" | python3 -m json.tool
  ```

---

## 6. My 15-Min Architect Notes & Day-End Learning Log
### Architect Notes (Fill Before Coding)
- Edge cases I want to watch:

### Day-End 3-Bullet Reflection (Fill After Verify)
- **What I built:**
- **What surprised me / broke:**
- **1 line for Day 21 RFC:**
