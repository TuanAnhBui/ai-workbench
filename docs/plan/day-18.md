# Day 18 — Durable Step Checkpointing, Fencing Tokens & `workbench-worker` (+ Drill 8)

- **Time Budget:** 3 hours (Heavy Distributed Systems Day: 20m Architect / 90m Build / 60m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** Martin Kleppmann — *6.1: Consensus* & *6.2: Raft* *(Bonus: 7.2 Linearizability)*
  - **EPUB:** *DDIA Ch. 10: Consistency and Consensus* + **Capstone Drill 8** (durable execution after worker crash; fencing tokens against zombie workers; never relying on wall clocks).
- **Goal:** Persist every completed workflow step (`run_steps`) with leases and monotonically increasing `fencing_token`s, add a standalone local `workbench-worker` CLI entrypoint (AKS-ready), and prove crash recovery without re-executing completed steps.
- **Best Practice & Placement Note:** Validating `WHERE id = :run_id AND fencing_token = :token` on every checkpoint write is the core safety mechanism of Temporal/Restate/DBOS. Running `python -m workbench_api.worker` locally lets you literally `kill -9` a real worker process—and maps 1:1 to deploying `workbench-api` + KEDA-scaled `workbench-worker` pods on AKS later.

> *Progressive Detail Note: Enrich exact SQL/payload details right after Day 14 based on your live codebase.*

## Exact Files to Create / Modify
- `services/workbench-api/src/workbench_api/db/models.py` + Alembic migration — `RunStep` (`UNIQUE(run_id, step_index)`) + `lease_owner`, `lease_expires_at`, `fencing_token` on `workflow_runs`.
- `services/workbench-api/src/workbench_api/services/executor.py` — lease acquisition, monotonic `fencing_token` increment, per-step checkpointing, `StaleFencingTokenError`, and `resume_run`.
- `services/workbench-api/src/workbench_api/worker.py` — standalone local worker entrypoint (`python -m workbench_api.worker`) with graceful `SIGTERM` handling.
- `services/workbench-api/src/workbench_api/routers/runs.py` — `POST /api/v1/workbench/runs/{run_id}/resume`.
- `services/workbench-api/tests/test_day_18.py`.

## Step-by-Step Execution Flow (YOU vs. Coding Assistant)
- **Phase 1 — [YOU — Manual, 20m]:** Run `make test`. Sketch the exact lease acquisition + monotonic `fencing_token` increment SQL and how `run_steps` (`UNIQUE(run_id, step_index)`) lets `/resume` skip Steps 1–3 and pick up at Step 4 while rejecting any zombie worker holding `fencing_token=1`. Fill in Architect Notes below.
- **Phase 2 — [CODING ASSISTANT — Plan & Build, 90m]:** Paste Template 2 (`day-18.md`) → approve Plan → assistant adds `RunStep` + lease/fencing migration, updates `WorkflowExecutor` with step checkpointing + `StaleFencingTokenError` + `resume_run`, builds standalone `worker.py` (~60 lines + `SIGTERM` handler), exposes `/runs/{id}/resume`, and writes `test_day_18.py`. **[YOU — Review Diff (High-Touch Day!)]:** Read every checkpoint SQL write in `executor.py`—confirm `WHERE id = :run_id AND fencing_token = :token` is enforced atomically on every step commit.
- **Phase 3 — [YOU — Break, Verify & Commit, 60m]:** Run `make test` (chaos crash + zombie worker tests), then **manually run a real `kill -9` test**: start `python -m workbench_api.worker` in terminal 2, kill it mid-run, restart it, call `/resume`, and verify `run_steps` in `psql` shows Steps 1–3 ran once and Steps 4–5 completed! Run Adversarial Review, fill reflection, and commit (`day-18: ...`).

## Success Criteria & Verification Test
- [ ] **Verification Test 1 (Chaos Crash & Resume):** Run a 5-step workflow with an injected crash right after Step 3 completes; call `/resume` and assert Steps 1–3 execution counters remain `1` (never re-executed) while Steps 4–5 finish cleanly.
- [ ] **Verification Test 2 (Zombie Worker Fencing):** Simulate an old worker with `fencing_token=1` attempting to write Step 4 after a new worker acquired `fencing_token=2`; assert the stale write is rejected.

## 15-Min Architect Notes & Day-End Reflection
- **Architect notes:**
- **Day-end 3 bullets:**
