# Day 12 — Multi-Tenant Isolation, Primary-Read Consistency & v2 RLS Hook

- **Time Budget:** 2 hours (15m Architect / 60m Build / 45m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** Hussein Nasser — *All Types of Database Replication Discussed*
  - **EPUB:** *DDIA Ch. 6: Replication* (Replication lag, read-your-writes & monotonic-read consistency—why stale replicas break approval checks).
- **Goal:** Harden strict `tenant_id` isolation across every DB query and RAG filter, route approval-critical reads strictly to primary, and leave a clean 2-line v2 PostgreSQL RLS hook in `db/session.py`.
- **Best Practice & Placement Note:** Centralizing `scoped_select(model, identity.tenant_id)` in `db/scoping.py` and `get_primary_session(identity)` / `get_replica_session(identity)` in `db/session.py` gives you airtight v1 tenant safety, testable read-after-write consistency (`SIMULATED_REPLICA_LAG_MS`), and a 2-line path to PostgreSQL RLS (`SET LOCAL app.current_tenant_id = :tenant_id`) in v2.

> *Progressive Detail Note: Enrich exact SQL/payload details right after Day 7 based on your live codebase.*

## Exact Files to Create / Modify
- `services/workbench-api/src/workbench_api/auth/provider.py` — strict `401` when `X-Tenant-Id` is missing on protected routes.
- `services/workbench-api/src/workbench_api/db/scoping.py` — `scoped_select(model, tenant_id)` enforced across all services/routers.
- `services/workbench-api/src/workbench_api/db/session.py` — `get_primary_session(identity)` + `get_replica_session(identity)` + documented v2 RLS hook.
- `services/workbench-api/src/workbench_api/services/{tool_registry,workflows}.py` — route `check_tool_approved()` and `check_workflow_approved()` strictly to primary.
- `services/workbench-api/tests/test_day_12.py`.

## Success Criteria & Verification Test
- [ ] **Verification Test 1 (Cross-Tenant Isolation):** Create a workflow + policy doc under `tenant_a`; query `/workflows/{id}`, `/workflows/{id}/run`, and `/rag/search` as `tenant_b`; assert strict `404` / empty results with zero leakage.
- [ ] **Verification Test 2 (Read-After-Write Approval):** With simulated replica lag enabled, approve a tool and immediately call `check_tool_approved()`; assert it sees `APPROVED` immediately via primary read.

## 15-Min Architect Notes & Day-End Reflection
- **Architect notes:**
- **Day-end 3 bullets:**
