# Day 20 — Immutable Audit Log, Stream Replay, RBAC & Feedback Loop (+ Drill 9)

- **Time Budget:** 2 hours (15m Architect / 60m Build / 45m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** Martin Kleppmann — *Turning the Database Inside Out* / *Is Kafka a Database?*
  - **EPUB:** *DDIA Ch. 13–14: A Philosophy of Streaming Systems & Doing the Right Thing* + **Capstone Drill 9** (combining batch + stream; rebuilding derived views from the log; Day 1 enterprise governance).
- **Goal:** Lock down RBAC (`non_tech_user` / `developer` / `admin`), record an immutable chain-of-custody audit log, prove DDIA Ch. 13 by rebuilding derived analytics views from the Redis Stream (`0-0`), and close the user feedback flywheel into Day 11's dataset exporter.
- **Best Practice & Placement Note:** Implement RBAC as composable FastAPI dependencies (`require_role("developer", "admin")`) inside `auth/provider.py` rather than scattered `if` checks in services.

> *Progressive Detail Note: Enrich exact SQL/payload details right after Day 14 based on your live codebase.*

## Exact Files to Create / Modify
- `services/workbench-api/src/workbench_api/auth/provider.py` — `require_role(*allowed_roles)` dependency (`403 Forbidden`).
- `services/workbench-api/src/workbench_api/db/models.py` + Alembic migration — append-only `AuditLog` and `RunFeedback`.
- `services/workbench-api/src/workbench_api/services/audit.py` — logs workflow approval, tool promotion, and every tool execution `(triggering_user, workflow_version, tool_version, approving_developer)`.
- `services/workbench-api/src/workbench_api/routers/audit.py` — `GET /api/v1/workbench/audit` (admin-only) & `POST /api/v1/workbench/admin/rebuild-analytics` (replays Redis Stream from `0-0`).
- `services/workbench-api/src/workbench_api/routers/runs.py` & `services/dataset_export.py` — `POST /api/v1/workbench/runs/{run_id}/feedback` wired into dataset export.
- `apps/workbench-web/` — top-nav role switcher, thumbs-up/down + output edit on `WorkflowRunner.tsx`, Audit Log table on `AdminMetrics.tsx`.
- `services/workbench-api/tests/test_day_20.py`.

## Success Criteria & Verification Test
- [ ] **Verification Test 1 (RBAC Block):** Call `/tools/{id}/promote` and `/audit` as `non_tech_user`; assert HTTP `403 Forbidden`.
- [ ] **Verification Test 2 (Full Chain of Custody):** Run an Approved Workflow calling a developer-promoted tool; query `/audit?run_id=...` as `admin` and verify `(triggering_user, workflow_version_id, tool_version, approving_developer_id)` are linked.
- [ ] **Verification Test 3 (Derived View Rebuild — DDIA Ch. 13):** Flush derived `tenant:{t}:stats:*` Redis counters, call `POST /api/v1/workbench/admin/rebuild-analytics`, and assert counters reconstruct identically from the append-only Redis Stream.
- [ ] Thumbs-down feedback with a corrected output persists and exports cleanly in `export_dataset.py`.

## 15-Min Architect Notes & Day-End Reflection
- **Architect notes:**
- **Day-end 3 bullets:**
