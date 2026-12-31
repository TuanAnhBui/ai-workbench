# Day 20 — Users/Roles UI, Clinical Audit Trail, Stream Replay & Feedback Loop (+ Drill 9)

- **Time Budget:** 2 hours (15m Architect / 60m Build / 45m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** Martin Kleppmann — *Turning the Database Inside Out* / *Is Kafka a Database?*
  - **EPUB:** *DDIA Ch. 13–14: A Philosophy of Streaming Systems & Doing the Right Thing* + **Capstone Drill 9** (combining batch + stream; rebuilding derived views from the log; Day 1 enterprise governance).
- **Goal:** Ship a simple **Users & Roles management API + frontend screen** (`user`, `sme`, `developer`, `admin`), enforce strict RBAC across all governance endpoints, record an immutable clinical chain-of-custody audit log `(triggering_user, workflow_version, approving_sme, tool_version, approving_developer)`, prove DDIA Ch. 13 by rebuilding derived analytics views from Redis Streams (`0-0`), and close the user feedback flywheel into Day 11's dataset exporter.
- **Best Practice & Placement Note:** Implement RBAC as composable FastAPI dependencies (`require_role("sme", "admin")`, `require_role("developer", "admin")`) inside `auth/provider.py` rather than scattered `if` checks in services.

> *Progressive Detail Note: Enrich exact SQL/payload details right after Day 14 based on your live codebase.*

## Exact Files to Create / Modify
- `services/workbench-api/src/workbench_api/auth/provider.py` — `require_role(*allowed_roles)` dependency (`403 Forbidden`) covering `user`, `sme`, `developer`, `admin`.
- `services/workbench-api/src/workbench_api/db/models.py` + Alembic migration — `UserAccount(id, tenant_id, email, display_name, role, is_active, created_at)`, append-only `AuditLog`, and `RunFeedback`.
- `services/workbench-api/src/workbench_api/services/audit.py` — logs SME workflow approval, developer tool promotion, and every tool execution `(triggering_user, workflow_version, approving_sme, tool_version, approving_developer)`.
- `services/workbench-api/src/workbench_api/routers/admin.py` — Users & Roles CRUD (`GET/POST/PATCH /api/v1/workbench/admin/users`, admin-only).
- `services/workbench-api/src/workbench_api/routers/audit.py` — `GET /api/v1/workbench/audit` (admin-only) & `POST /api/v1/workbench/admin/rebuild-analytics` (replays Redis Stream from `0-0`).
- `services/workbench-api/src/workbench_api/routers/runs.py` & `services/dataset_export.py` — `POST /api/v1/workbench/runs/{run_id}/feedback` wired into dataset export.
- `apps/workbench-web/` — top-nav user/role switcher (`user` / `sme` / `developer` / `admin`), Users & Roles management table + Audit Log on `AdminMetrics.tsx`, thumbs-up/down + annotation edit capture on `WorkflowRunner.tsx`.
- `services/workbench-api/tests/test_day_20.py`.

## Step-by-Step Execution Flow (YOU vs. Coding Assistant)
- **Phase 1 — [YOU — Manual, 15m]:** Run `make test`. Write out the 4-role RBAC permission matrix (`user`, `sme`, `developer`, `admin`) across all endpoints and trace how `POST /admin/rebuild-analytics` proves DDIA Ch. 13 ("turning the database inside out") by flushing `tenant:{t}:stats:*` and replaying Redis Streams from `0-0`. Fill in Architect Notes below.
- **Phase 2 — [CODING ASSISTANT — Plan & Build, 60m]:** Paste Template 2 (`day-20.md`) → approve Plan → assistant adds `require_role(...)` in `auth/provider.py`, `UserAccount` + `AuditLog` + `RunFeedback` migration, `services/audit.py`, `/admin/users` CRUD, `/audit`, `/admin/rebuild-analytics`, `/runs/{id}/feedback` wired into `dataset_export.py`, frontend role switcher + Users/Roles + Audit Log UI, and `test_day_20.py`. **[YOU — Review Diff]:** Audit every router file to verify `require_role(...)` is enforced at the route boundary and `AuditLog` is strictly append-only (no update/delete endpoints).
- **Phase 3 — [YOU — Break, Verify & Commit, 45m]:** Run `make test`, manually test the 4-role switcher in `apps/workbench-web/` (create a user, assign `sme`/`developer` role, submit thumbs-down annotation edit, check Audit Log table, trigger stream rebuild), run Adversarial Review, fill reflection, and commit (`day-20: ...`).

## Success Criteria & Verification Test
- [ ] **Verification Test 1 (4-Role RBAC Matrix):** Verify `user` gets `403` on `/workflows/{id}/approve`, `/tools/{id}/promote`, and `/audit`; verify `sme` can approve workflows (`200`) but gets `403` on `/tools/{id}/promote`; verify `developer` can promote tools (`200`) but gets `403` on `/workflows/{id}/approve`; verify `admin` can create/assign user roles via `/admin/users`.
- [ ] **Verification Test 2 (Full Clinical Chain of Custody):** Run an Approved Workflow calling a developer-promoted tool; query `/audit?run_id=...` as `admin` and verify `(triggering_user, workflow_version_id, approving_sme_id, tool_version, approving_developer_id)` are linked.
- [ ] **Verification Test 3 (Derived View Rebuild — DDIA Ch. 13):** Flush derived `tenant:{t}:stats:*` Redis counters, call `POST /api/v1/workbench/admin/rebuild-analytics`, and assert counters reconstruct identically from the append-only Redis Stream.
- [ ] Thumbs-down feedback with a corrected annotation persists and exports cleanly in `export_dataset.py`.

## 15-Min Architect Notes & Day-End Reflection
- **Architect notes:**
- **Day-end 3 bullets:**
