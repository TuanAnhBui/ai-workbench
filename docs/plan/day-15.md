# Day 15 — Optimistic Concurrency Control & Idempotent Write Tools

- **Time Budget:** 2 hours (15m Architect / 60m Build / 45m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** Hussein Nasser — *Serializable vs Repeatable Read* & Martin Kleppmann — *7.1: Two-Phase Commit*
  - **EPUB:** *DDIA Ch. 8: Transactions* (Lost updates, compare-and-set optimistic concurrency, idempotency for external side effects).
- **Goal:** Prevent concurrent workflow edits from silently overwriting each other (`409 Conflict`) and guarantee write-action tools (`send_audit_email`, `create_compliance_ticket`) execute at most once.
- **Best Practice & Placement Note:** Never check `version_lock` in Python (`if wf.version == expected:`)—push it into a single atomic SQL `UPDATE ... SET version_lock = version_lock + 1 WHERE id = :id AND tenant_id = :t AND version_lock = :expected` and enforce idempotency with a Postgres `PRIMARY KEY` + `ON CONFLICT DO NOTHING`.

> *Progressive Detail Note: Enrich exact SQL/payload details right after Day 14 based on your live codebase.*

## Exact Files to Create / Modify
- `services/workbench-api/src/workbench_api/db/models.py` + Alembic migration — `ToolIdempotencyKey` (`idempotency_key PK`) and `SideEffectLedger`.
- `services/workbench-api/src/workbench_api/services/idempotency.py` — `execute_idempotent_tool(session, key, tenant_id, fn)` using atomic `ON CONFLICT DO NOTHING`.
- `services/workbench-api/src/workbench_api/tools/builtin.py` — add `send_audit_email` and `create_compliance_ticket` wrapped in `execute_idempotent_tool`.
- `services/workbench-api/src/workbench_api/services/workflows.py` & `routers/workflows.py` — `PATCH /api/v1/workbench/workflows/{id}` requiring `expected_version: int`.
- `services/workbench-api/tests/test_day_15.py`.

## Step-by-Step Execution Flow (YOU vs. Coding Assistant)
- **Phase 1 — [YOU — Manual, 15m]:** Run `make test`. Write out the exact atomic SQL `UPDATE workflows SET ..., version_lock = version_lock + 1 WHERE id = :id AND tenant_id = :t AND version_lock = :expected` and the `INSERT INTO tool_idempotency_keys ... ON CONFLICT DO NOTHING` flow (why checking in Python causes TOCTOU race conditions). Fill in Architect Notes below.
- **Phase 2 — [CODING ASSISTANT — Plan & Build, 60m]:** Paste Template 2 (`day-15.md`) → approve Plan → assistant adds `ToolIdempotencyKey` & `SideEffectLedger` migration, `services/idempotency.py`, `send_audit_email` + `create_compliance_ticket`, `PATCH /workflows/{id}` (`409 Conflict`), and `test_day_15.py`. **[YOU — Review Diff (High-Touch Day!)]:** Read every SQL statement in `workflows.py` and `idempotency.py` to confirm compare-and-set and `ON CONFLICT DO NOTHING` happen atomically in Postgres, never via Python `if` checks.
- **Phase 3 — [YOU — Break, Verify & Commit, 45m]:** Run `make test` (confirm concurrent `asyncio.gather` write calls produce **exactly 1 row** in `side_effect_ledger` and stale edit gets `409`), inspect `side_effect_ledger` in `psql`, run Adversarial Review, fill reflection, and commit (`day-15: ...`).

## Success Criteria & Verification Test
- [ ] **Verification Test 1 (Lost Update Prevention):** Two users read workflow at `version_lock=1`; User A saves (`200`, now `2`); User B saves with `expected_version=1` and receives HTTP `409 Conflict`.
- [ ] **Verification Test 2 (Exactly-Once Write Tool):** Fire two concurrent calls (`asyncio.gather`) to `create_compliance_ticket` with the same `idempotency_key`; assert both return the identical ticket ID and `side_effect_ledger` has **exactly 1 row**.

## 15-Min Architect Notes & Day-End Reflection
- **Architect notes:**
- **Day-end 3 bullets:**
