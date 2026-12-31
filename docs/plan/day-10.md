# Day 10 — Immutable Tool Schema Registry (`v1`/`v2`, `global`/`tenant` Scope & HTTP/MCP Adapters)

- **Time Budget:** 2 hours (15m Architect / 60m Build / 45m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** ByteByteGo — *JSON vs Protobuf vs Avro*
  - **EPUB:** *DDIA Ch. 5: Encoding and Evolution* (Forward/backward compatibility; never mutating live schemas in place).
- **Goal:** Build a versioned, immutable `ToolRegistry` supporting `python_builtin`, `python_sandbox`, `http_api`, and `mcp_tool` adapters plus `scope: "global" | "tenant"` (SaaS-ready platform catalog + private tenant tools), pin exact tool versions in saved workflows, and ship a schema compatibility checker.
- **Best Practice & Placement Note:** Store only secret *reference names* (e.g., `ENV:ERP_API_TOKEN`) inside `connection_config_json`—never raw secrets in Postgres. Put compatibility logic in `services/tool_registry.py` with a thin CLI wrapper in `scripts/check_tool_compat.py` for CI pipelines.

> *Progressive Detail Note: Enrich exact SQL/payload details right after Day 7 based on your live codebase.*

## Exact Files to Create / Modify
- `services/workbench-api/src/workbench_api/db/models.py` + Alembic migration — `ToolDefinition(id, tenant_id, scope, name, version, execution_mode, status, input_schema_json, output_schema_json, connection_config_json, code_or_handler, created_at)` (`scope` ∈ `global | tenant`) with `UNIQUE(tenant_id, name, version)`.
- `services/workbench-api/src/workbench_api/schemas/tools.py` — `ToolVersionCreate`, `ToolResponse`, `CompatCheckResponse`.
- `services/workbench-api/src/workbench_api/services/tool_registry.py` — immutable registry (`409 Conflict` on mutating `APPROVED` versions), `ToolAdapter` protocol (`PythonBuiltinAdapter` + `HttpOrMcpAdapter` stub tested against a local mock endpoint), seeds all 6 built-in tools (including `web_search`) as `v1` `APPROVED`, and `check_schema_compatibility`.
- `services/workbench-api/src/workbench_api/schemas/workflow.py` & `services/executor.py` — pin and resolve exact `(tool_name, tool_version)`.
- `services/workbench-api/src/workbench_api/routers/tools.py` — `GET /tools`, `POST /tools/{name}/versions`, `POST /tools/{name}/check-compat`.
- `services/workbench-api/scripts/check_tool_compat.py` & `services/workbench-api/tests/test_day_10.py`.

## Step-by-Step Execution Flow (YOU vs. Coding Assistant)
- **Phase 1 — [YOU — Manual, 15m]:** Run `make test`. List which JSON Schema changes are **BREAKING** (removed/renamed required field, narrowed type, new required field without default) vs. **COMPATIBLE** (new optional field), and design `ToolAdapter` for `python_builtin | python_sandbox | http_api | mcp_tool` + `scope: global|tenant`. Fill in Architect Notes below.
- **Phase 2 — [CODING ASSISTANT — Plan & Build, 60m]:** Paste Template 2 (`day-10.md`) → approve Plan → assistant builds `ToolDefinition` migration, `services/tool_registry.py` (`409` immutability, `ToolAdapter` + local mock `HttpOrMcpAdapter`), pins `tool_version` in `WorkflowExecutor`, builds `scripts/check_tool_compat.py`, and writes `test_day_10.py`. **[YOU — Review Diff]:** Read `tool_registry.py` to confirm `APPROVED` schemas can never be mutated in place and `connection_config_json` never stores raw secrets.
- **Phase 3 — [YOU — Break, Verify & Commit, 45m]:** Run `make test`, manually run `scripts/check_tool_compat.py` on `erp_lookup` `v1` vs. breaking `v2`, verify `v1`-pinned workflow still runs cleanly, run Adversarial Review, fill reflection, and commit (`day-10: ...`).

## Success Criteria & Verification Test
- [ ] Mutating an `APPROVED` tool version's schema in place returns HTTP `409 Conflict`.
- [ ] `check_tool_compat.py` flags removed/renamed required fields as `BREAKING` and optional additions as `COMPATIBLE`.
- [ ] **Verification Test (Zero-Breakage Upgrade):** Register `erp_lookup` `v1` and pin an Approved Workflow to `v1`; register `erp_lookup` `v2` with a renamed required field; assert the `v1`-pinned workflow still runs cleanly while `check-compat` flags `v2` as breaking.

## 15-Min Architect Notes & Day-End Reflection
- **Architect notes:**
- **Day-end 3 bullets:**
