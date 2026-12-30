# Week 2 Detailed Build Plan (Days 8–14): Trace Split, Versioning, Scale & Model Gateway

> **Week 2 Goal:** Harden the Week 1 prototype into a multi-tenant, cost-efficient, version-safe microservice—separating write-heavy traces from the control plane, locking down immutable tool schemas, isolating tenants, and routing/caching all LLM traffic through a unified `ModelGateway`.

*Path shorthand used below:* `API = services/workbench-api/src/workbench_api` | `SCRIPTS = services/workbench-api/scripts` | `TESTS = services/workbench-api/tests` | `WEB = apps/workbench-web/src`

---

## Day 8 — Separate Control Plane vs. Append-Only Trace Store
- **Course Theory:** *DDIA Ch. 4* (Storage engines: B-Trees for transactional read/update-in-place control plane vs. LSM-Trees / append-only logs for write-heavy telemetry).
- **Applied to Capstone:** Decouple high-write execution traces (`chat_turns`, `llm_traces`, `tool_io`) into an asynchronous append-only store so trace logging never blocks control-plane queries.
- **Best Practice & Placement Note:** Start and gracefully drain `AsyncTraceWriter` inside FastAPI's `lifespan` context manager in `API/main.py` (never via deprecated `@app.on_event`). Keeping trace envelopes uniform (`event_id`, `tenant_id`, `correlation_id`, `source="ai-workbench"`) means forwarding traces to a company-wide OpenTelemetry/ClickHouse/Kafka sink later requires zero schema redesign.

### Exact Files to Write
- `API/db/models.py` + Alembic migration: append-only `ExecutionTrace(trace_id, tenant_id, run_id, workflow_version_id, event_type, payload_json, latency_ms, tokens, created_at)` with minimal index `(tenant_id, created_at)`.
- `API/services/traces.py`: `AsyncTraceWriter` using `asyncio.Queue` (flushes every 200ms or 50 events to `execution_traces` + rotating JSONL under `data/traces/traces_YYYY-MM-DD.jsonl`).
- `API/main.py`: start/flush `trace_writer` in `lifespan`.
- `API/services/chat.py`, `API/services/packer.py`, `API/services/executor.py`: emit traces via non-blocking `trace_writer.enqueue(...)`.
- `TESTS/test_day_08.py`.

### Step-by-Step Build Checklist
- [ ] Add `execution_traces` migration (`make migrate`).
- [ ] Implement `AsyncTraceWriter` with batch flushing + graceful shutdown flush.
- [ ] Wire non-blocking trace enqueuing into chat, packer, and executor.
- [ ] Write and run `TESTS/test_day_08.py`.

### Day 8 Success Criteria
- [ ] Enqueuing a trace never awaits a DB commit on the request hot path.
- [ ] All buffered traces flush durably on batch interval and on clean shutdown.
- [ ] **Verification Test (Write Isolation Load Test):** Fire 500 concurrent trace writes while polling `GET /api/v1/workbench/workflows` 50 times; assert control-plane p95 read latency stays flat (`< 50ms`) and all 500 traces persist after flush.

---

## Day 9 — Trace Viewer & Finetuning-Readiness Classifier (+ Capstone Drill 4 + Midpoint Mock Review)
- **Course Theory:** *AI Engineering Ch. 7* (When to finetune/distill vs. prompt/RAG: high volume, stable schema, high success rate, meaningful cost/latency savings).
- **Applied to Capstone:** Build an admin analytics service that ranks Approved Workflows and flags true distillation candidates.
- **Best Practice & Placement Note:** Keep model pricing constants in `API/config.py` (not hardcoded in SQL or services) so updating model prices or adding a company-hosted vLLM model is a config change.

### Exact Files to Write
- `API/config.py`: model pricing table (`MODEL_COSTS_PER_1K_TOKENS`).
- `API/schemas/admin.py`: `DistillationCandidateResponse`.
- `API/services/candidates.py`: aggregates `workflow_runs` + `step_metrics` per `workflow_version_id` (`run_count`, `success_rate`, `avg_cost_usd`, `p95_latency_ms`) and applies configurable readiness rules (`run_count >= 25`, `success_rate >= 0.95`, high cost or p95 latency).
- `API/routers/admin.py`: `GET /api/v1/workbench/admin/candidates`.
- `WEB/pages/AdminMetrics.tsx`: add **Distillation Candidates** table.
- `TESTS/test_day_09.py`.

### Step-by-Step Build Checklist
- [ ] Add cost estimation helper and `services/candidates.py` aggregation query.
- [ ] Expose `GET /api/v1/workbench/admin/candidates` and wire `AdminMetrics.tsx`.
- [ ] Write `TESTS/test_day_09.py` with a 50-run seeder across 3 workflows.

### Day 9 Success Criteria
- [ ] `GET /api/v1/workbench/admin/candidates` accurately computes `run_count`, `success_rate`, `avg_cost_usd`, and `p95_latency_ms`.
- [ ] **Verification Test (Classifier Precision):** Seed 50 runs across 3 workflows—(A) 35 runs, 97% success, high cost; (B) 10 runs, 100% success; (C) 30 runs, 60% success—and assert **only Workflow A** is flagged `distillation_ready == True`.

---

## Day 10 — Immutable Tool Schema Registry (v1 / v2)
- **Course Theory:** *DDIA Ch. 5* (Encoding & schema evolution: forward/backward compatibility, never mutating live contracts in place).
- **Applied to Capstone:** Version every Approved Tool immutably `(tenant_id, name, version)` and pin every saved `WorkflowSpec` step to an exact `tool_version`.
- **Best Practice & Placement Note:** Put the schema compatibility checker in `API/services/tool_registry.py` and expose a thin CLI wrapper in `SCRIPTS/check_tool_compat.py`. That way it works both inside CI pipelines before deploying new tool versions *and* inside the FastAPI API.

### Exact Files to Write
- `API/db/models.py` + Alembic migration: `ToolDefinition(id, tenant_id, name, version, execution_mode, status, input_schema_json, output_schema_json, connection_config_json, code_or_handler, created_at)` with `UNIQUE(tenant_id, name, version)`, where `execution_mode` ∈ `python_builtin | python_sandbox | http_api | mcp_tool` and `connection_config_json` stores endpoint URLs + secret *reference names* (never raw secrets).
- `API/schemas/tools.py`: `ToolVersionCreate`, `ToolResponse`, `CompatCheckResponse`.
- `API/services/tool_registry.py`: immutable registry (rejects in-place schema mutation of `APPROVED` versions with `409 Conflict`), `ToolAdapter` protocol (`PythonBuiltinAdapter`, `HttpOrMcpAdapter` stub tested against a local mock internal API/MCP endpoint), seeds the 6 built-in tools (including `web_search` as `http_api`) as `v1` `APPROVED`, and implements `check_schema_compatibility(v1_schema, v2_schema)`.
- `API/schemas/workflow.py` & `API/services/executor.py`: pin `tool_version` on workflow steps and resolve exact `(name, version)` at runtime.
- `API/routers/tools.py`: `GET /api/v1/workbench/tools`, `POST /api/v1/workbench/tools/{name}/versions`, `POST /api/v1/workbench/tools/{name}/check-compat`.
- `SCRIPTS/check_tool_compat.py`: CLI wrapper for CI/developer checks.
- `TESTS/test_day_10.py`.

### Step-by-Step Build Checklist
- [ ] Add `tools` table migration and seed built-in `v1` tools.
- [ ] Enforce immutability (`409 Conflict`) and update `WorkflowExecutor` to resolve pinned `(tool_name, tool_version)`.
- [ ] Implement `check_schema_compatibility` + `SCRIPTS/check_tool_compat.py`.
- [ ] Write and run `TESTS/test_day_10.py`.

### Day 10 Success Criteria
- [ ] Attempting to mutate `parse_csv` `v1` schema in place returns HTTP `409 Conflict`.
- [ ] `check_tool_compat.py` flags removed/renamed required fields as `BREAKING` and optional additions as `COMPATIBLE`.
- [ ] **Verification Test (Zero-Breakage Upgrade):** Register `erp_lookup` `v1` and pin an Approved Workflow to `v1`; register `erp_lookup` `v2` with a renamed required field; assert the `v1`-pinned workflow still runs cleanly while `check-compat` flags `v2` as breaking.

---

## Day 11 — Automated Dataset Export Pipeline (+ Capstone Drill 5)
- **Course Theory:** *AI Engineering Ch. 8* (Dataset engineering: quality filtering, PII scrubbing, exact & near-duplicate removal).
- **Applied to Capstone:** Export clean, PII-redacted, deduplicated JSONL training/eval datasets from production traces.
- **Best Practice & Placement Note:** Keep the pure transformation logic (PII redaction + deduplication) in `API/services/dataset_export.py` and the CLI runner in `SCRIPTS/export_dataset.py`. Separating pure data transforms from DB I/O makes regex/dedup edge cases trivial to test and reuse in future Airflow/Prefect batch jobs.

### Exact Files to Write
- `API/services/dataset_export.py`: PII redactor (emails, phones, SSNs, credit cards, API keys `sk-...`, `Bearer ...`, `AKIA...`), exact hash + n-gram Jaccard near-dedup (`>= 0.92`), and OpenAI-format JSONL serializer.
- `SCRIPTS/export_dataset.py`: CLI (`cd services/workbench-api && .venv/bin/python scripts/export_dataset.py --tenant-id ... --workflow-id ... --out ../../data/exports/dataset.jsonl`).
- `TESTS/test_day_11.py`.

### Step-by-Step Build Checklist
- [ ] Implement PII redaction and exact/near-duplicate filtering in `API/services/dataset_export.py`.
- [ ] Build `SCRIPTS/export_dataset.py` CLI reading successful runs from Postgres.
- [ ] Write and run `TESTS/test_day_11.py`.

### Day 11 Success Criteria
- [ ] Exported JSONL validates line-by-line with `{"messages": [...], "metadata": {...}}`.
- [ ] **Verification Test (PII & Dedup Gate):** Seed traces containing a fake API key (`sk-proj-secret1234567890`), email (`ceo@acme.com`), and duplicate trajectories; run exporter and assert zero raw secrets/emails appear, placeholders are present, and duplicates collapse to 1 row.

---

## Day 12 — Multi-Tenant Isolation & Read-After-Write Consistency
- **Course Theory:** *DDIA Ch. 6* (Replication, replication lag, read-your-writes & monotonic-read consistency).
- **Applied to Capstone:** Harden `tenant_id` enforcement across every repository/RAG query and ensure approval-critical checks always read from the strongly consistent primary DB path.
- **Best Practice & Placement Note:** Centralize query scoping in `API/db/scoping.py` (`scoped_select(model, identity.tenant_id)`) and centralize primary vs. replica session selection in `API/db/session.py` (`get_primary_session` vs `get_replica_session`). Even if you run one Postgres container locally, building the primary/replica seam now (with a `SIMULATED_REPLICA_LAG_MS` test hook) lets you prove DDIA Ch. 6 consistency guarantees for real and deploy against AWS RDS/Cloud SQL read replicas later with zero code changes.

### Exact Files to Write
- `API/auth/provider.py`: enforce strict `401` when `X-Tenant-Id` is missing on protected routes (outside local default toggle).
- `API/db/scoping.py`: `scoped_select(model, tenant_id)` helper + audit across all services/routers.
- `API/db/session.py`: explicit `get_primary_session(identity)` and `get_replica_session(identity)` (with `SIMULATED_REPLICA_LAG_MS` test hook) + documented **v2 PostgreSQL RLS hook** (`SET LOCAL app.current_tenant_id = :tenant_id` on transaction start) so enabling database-enforced RLS in v2 requires zero service rewrites.
- `API/services/tool_registry.py` & `API/services/workflows.py`: route `check_tool_approved()` and `check_workflow_approved()` strictly to `get_primary_session()`.
- `TESTS/test_day_12.py`.

### Step-by-Step Build Checklist
- [ ] Audit every SQL query and `rag.hybrid_search` call to verify strict `tenant_id` scoping.
- [ ] Implement `get_primary_session()` / `get_replica_session()` and wire approval checks to primary.
- [ ] Write and run `TESTS/test_day_12.py`.

### Day 12 Success Criteria
- [ ] **Verification Test 1 (Cross-Tenant Isolation):** Create a workflow and policy doc under `tenant_a`; query `/workflows/{id}`, `/workflows/{id}/run`, and `/rag/search` as `tenant_b`; assert strict `404` / empty results with zero leakage.
- [ ] **Verification Test 2 (Read-After-Write Approval):** Enable simulated replica lag, approve a tool, and immediately call `check_tool_approved()`; assert it sees `APPROVED` immediately via primary read.

---

## Day 13 — Tenant Partitioning & Redis Rate Limiting
- **Course Theory:** *DDIA Ch. 7* (Sharding/partitioning, hot keys, noisy-neighbor isolation).
- **Applied to Capstone:** Prevent one noisy department from starving others using a Redis sliding-window rate limiter and standardized `tenant:{tenant_id}:...` Redis key namespaces.
- **Best Practice & Placement Note:** Put rate limiting in `API/middleware/rate_limit.py` as a FastAPI dependency (so you can apply stricter limits to expensive endpoints like `/run` and `/chat` without throttling `/healthz` or `/metrics`). Use an atomic Redis Lua script or pipeline (`ZREMRANGEBYSCORE` + `ZCARD` + `ZADD` + `EXPIRE`) to avoid race conditions under concurrent bursts.

### Exact Files to Write
- `API/middleware/rate_limit.py`: `TenantRateLimiter` sliding-window limiter keyed by `tenant:{tenant_id}:ratelimit:{bucket}`, returning `429 Too Many Requests` + `Retry-After` + `X-RateLimit-Remaining`.
- `API/routers/runs.py` & `API/routers/chat.py`: attach rate-limit dependency.
- `TESTS/test_day_13.py`.

### Step-by-Step Build Checklist
- [ ] Implement `TenantRateLimiter` against real Redis (`infra/docker-compose.yml`).
- [ ] Attach to `/workflows/{id}/run` and `/sessions/{id}/chat`.
- [ ] Write and run `TESTS/test_day_13.py`.

### Day 13 Success Criteria
- [ ] Responses include `X-RateLimit-Limit` and `X-RateLimit-Remaining`; throttled requests return HTTP `429` with numeric `Retry-After`.
- [ ] **Verification Test (Noisy Neighbor Isolation):** Blast 20 requests from `tenant_a` (limit=5/min) while `tenant_b` sends 1 request; assert `tenant_a` gets `429` after request 5 while `tenant_b` succeeds (`200`) immediately.

---

## Day 14 — Model Gateway, Prompt Prefix Caching & Semantic Cache (+ Capstone Drill 6)
- **Course Theory:** *AI Engineering Ch. 9* (Inference optimization: KV/prefix caching, model routing, semantic/exact caching).
- **Applied to Capstone:** Consolidate every LLM call behind `API/llm/gateway.py` with static-prefix prompt ordering, fast/strong routing, and tenant-scoped Redis caching.
- **Best Practice & Placement Note:** Having routed all calls through `llm/client.py` since Day 1 pays off today: upgrading to `ModelGateway` means adding caching, routing, and Day 17 guardrails in **one central chokepoint**—exactly how enterprise AI platforms govern cost and safety.

### Exact Files to Write
- `API/llm/gateway.py`: `ModelGateway.complete(tenant_id, task_type, static_prefix, dynamic_input, response_schema=None)` with:
  1. Static prefix layout (system prompt + guidelines + pinned tool schemas at top for KV/prefix caching).
  2. Task-based routing (`classify | extract | eval_simple` → `LLM_FAST_MODEL`; `pack | synthesize | draft_tool` → `LLM_STRONG_MODEL`).
  3. Tenant-scoped Redis cache (`tenant:{tenant_id}:llmcache:{sha256}`).
  4. Telemetry logging (`cache_hit`, `model_routed`, `estimated_cost_usd`, `saved_cost_usd`).
- Refactor `services/chat.py`, `services/packer.py`, `services/evals.py`, `services/executor.py` to call `ModelGateway`.
- `API/routers/metrics.py`: add cache-hit rate & cost savings to `GET /api/v1/workbench/metrics/gateway`.
- `TESTS/test_day_14.py`.

### Step-by-Step Build Checklist
- [ ] Implement `ModelGateway` with prefix ordering, routing table, and Redis cache.
- [ ] Migrate all LLM call sites to `ModelGateway` and expose `/metrics/gateway`.
- [ ] Write and run `TESTS/test_day_14.py`.

### Day 14 Success Criteria
- [ ] Classification steps route to `LLM_FAST_MODEL` while packing/synthesis routes to `LLM_STRONG_MODEL`.
- [ ] **Verification Test (Cache Hit Proof):** Run the same Approved Workflow twice on identical input (`expenses_feb.csv`); assert Run 1 has `cache_hit == False` and Run 2 has `cache_hit == True`, near-zero LLM latency (`< 20ms`), and `\$0` incremental cost.
- [ ] **Week 2 Milestone:** Multi-tenant, rate-limited, cached, version-safe microservice with async trace logging and PII-safe dataset export.
