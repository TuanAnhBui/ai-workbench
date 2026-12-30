# Day 14 — Model Gateway, Prompt Prefix Caching & Semantic Cache (+ Drill 6)

- **Time Budget:** 2 hours (15m Architect / 60m Build / 45m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** Whiteboard explainer on *vLLM, PagedAttention, KV Cache & FlashAttention*
  - **EPUB:** *AI Engineering Ch. 9: Inference Optimization* + **Capstone Drill 6** (read-after-write approval lag; tenant sharding; KV/prefix caching for repeated Monday-morning workflows).
- **Goal:** Consolidate all LLM traffic behind a single `ModelGateway` with static-prefix prompt ordering (for KV caching), fast/strong task routing, and tenant-scoped Redis caching.
- **Best Practice & Placement Note:** Having routed all calls through `llm/client.py` since Day 1 means upgrading to `llm/gateway.py` today gives you **one central chokepoint** for routing, caching, cost telemetry, and Day 17 guardrails.

> *Progressive Detail Note: Enrich exact SQL/payload details right after Day 7 based on your live codebase.*

## Exact Files to Create / Modify
- `services/workbench-api/src/workbench_api/llm/gateway.py` — `ModelGateway.complete(tenant_id, task_type, static_prefix, dynamic_input, response_schema=None)` with static prefix at top, routing (`classify|extract|eval_simple` → `LLM_FAST_MODEL`; `pack|synthesize|draft_tool` → `LLM_STRONG_MODEL`), Redis cache (`tenant:{tenant_id}:llmcache:{sha256}`), and telemetry (`cache_hit`, `model_routed`, `estimated_cost_usd`, `saved_cost_usd`).
- Refactor `services/{chat,packer,evals,executor}.py` to call `ModelGateway`.
- `services/workbench-api/src/workbench_api/routers/metrics.py` — `GET /api/v1/workbench/metrics/gateway`.
- `services/workbench-api/tests/test_day_14.py`.

## Success Criteria & Verification Test
- [ ] Classification tasks route to `LLM_FAST_MODEL` while packing/synthesis routes to `LLM_STRONG_MODEL`.
- [ ] **Verification Test (Cache Hit Proof):** Run the same Approved Workflow twice on identical input (`clinical_notes_batch2.csv`); assert Run 1 has `cache_hit == False` and Run 2 has `cache_hit == True`, near-zero LLM latency (`< 20ms`), and `\$0` incremental cost.
- [ ] **Week 2 Milestone:** *(After today, enrich `day-15.md` – `day-21.md` to match your live codebase!)*

## 15-Min Architect Notes & Day-End Reflection
- **Architect notes:**
- **Day-end 3 bullets:**
