# Day 8 — Separate Control Plane vs. Append-Only Trace Store

- **Time Budget:** 2 hours (15m Architect / 60m Build / 45m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** ByteMonk / HotShard — *B-Trees vs LSM-Trees & SSTables*
  - **EPUB:** *DDIA Ch. 4: Storage and Retrieval* (B-Tree update-in-place control plane vs. LSM/append-only high-write logs).
- **Goal:** Decouple high-volume execution traces (`chat_turns`, `llm_traces`, `tool_io`) into an asynchronous append-only store so trace logging never blocks control-plane reads/writes.
- **Best Practice & Placement Note:** Start and gracefully drain `AsyncTraceWriter` inside FastAPI's `lifespan` in `main.py`. Keep trace envelopes uniform (`event_id`, `tenant_id`, `correlation_id`, `source="ai-workbench"`) for future platform SIEM/ClickHouse/Kafka forwarding.

> *Progressive Detail Note: Enrich exact SQL/payload details right after Day 7 based on your live codebase.*

## Exact Files to Create / Modify
- `services/workbench-api/src/workbench_api/db/models.py` + Alembic migration — append-only `ExecutionTrace` (minimal index `(tenant_id, created_at)`).
- `services/workbench-api/src/workbench_api/services/traces.py` — `AsyncTraceWriter` (`asyncio.Queue` batch flush every 200ms or 50 events to Postgres + rotating JSONL `data/traces/traces_YYYY-MM-DD.jsonl`).
- `services/workbench-api/src/workbench_api/main.py` — start/drain `trace_writer` in `lifespan`.
- `services/workbench-api/src/workbench_api/services/{chat,packer,executor}.py` — non-blocking `trace_writer.enqueue(...)`.
- `services/workbench-api/tests/test_day_08.py`.

## Step-by-Step Execution Flow (YOU vs. Coding Assistant)
- **Phase 1 — [YOU — Manual, 15m]:** Run `make test` for a clean baseline. Sketch why `execution_traces` needs minimal indexes and how `asyncio.Queue` decouples request hot paths from disk/DB writes (plus clean shutdown flush on `SIGTERM`). Fill in Architect Notes below.
- **Phase 2 — [CODING ASSISTANT — Plan & Build, 60m]:** Paste Template 2 (`day-08.md`) → approve Plan → assistant builds `ExecutionTrace` migration, `AsyncTraceWriter` (Postgres + rotating JSONL), `main.py` `lifespan` hook, non-blocking enqueue calls, and `test_day_08.py`. **[YOU — Review Diff]:** Read `services/traces.py` and `main.py` `lifespan` to verify zero `await session.commit()` on the request path and clean queue drain on shutdown.
- **Phase 3 — [YOU — Break, Verify & Commit, 45m]:** Run `make test` (confirm 500 concurrent writes don't spike `GET /workflows` p95), inspect `data/traces/traces_*.jsonl` & `psql` row count, run Adversarial Review, fill 3-bullet reflection, and commit (`day-08: ...`).

## Success Criteria & Verification Test
- [ ] Enqueuing a trace never awaits a DB commit on the request hot path; clean shutdown flushes all buffered events.
- [ ] **Verification Test (Write Isolation Load Test):** Fire 500 concurrent trace writes while polling `GET /api/v1/workbench/workflows` 50 times; assert control-plane p95 read latency stays flat (`< 50ms`) and all 500 traces persist after flush.

## 15-Min Architect Notes & Day-End Reflection
- **Architect notes:**
- **Day-end 3 bullets:**
