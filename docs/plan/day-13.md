# Day 13 — Tenant Partitioning, `TenantPlan` Metering & Redis Rate Limiting

- **Time Budget:** 2 hours (15m Architect / 60m Build / 45m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** ByteByteGo — *Consistent Hashing & Database Sharding*
  - **EPUB:** *DDIA Ch. 7: Sharding* (Partitioning across tenants, hot keys, noisy-neighbor isolation).
- **Goal:** Protect the workbench from noisy-neighbor departments with an atomic Redis sliding-window rate limiter per `tenant_id` driven by a lightweight `TenantPlan` tier config (`starter | pro | enterprise`, SaaS metering seam—zero billing code in v1) and standardized `tenant:{tenant_id}:...` Redis namespaces.
- **Best Practice & Placement Note:** Implement rate limiting as a FastAPI dependency in `middleware/rate_limit.py` (throttling expensive `/run` and `/chat` endpoints without blocking `/healthz` or `/metrics`), backed by an atomic Redis sorted-set pipeline/Lua script (`ZREMRANGEBYSCORE`, `ZCARD`, `ZADD`, `EXPIRE`).

> *Progressive Detail Note: Enrich exact SQL/payload details right after Day 7 based on your live codebase.*

## Exact Files to Create / Modify
- `services/workbench-api/src/workbench_api/config.py` — `TENANT_PLANS` config dict (`starter`, `pro`, `enterprise` defining runs/min & monthly run/token quota ceilings for future SaaS billing).
- `services/workbench-api/src/workbench_api/middleware/rate_limit.py` — `TenantRateLimiter` keyed by `tenant:{tenant_id}:ratelimit:{bucket}` + monthly usage counter `tenant:{tenant_id}:usage:YYYY-MM`, returning `429 Too Many Requests`, `Retry-After`, `X-RateLimit-Limit`, `X-RateLimit-Remaining`.
- `services/workbench-api/src/workbench_api/routers/{runs,chat}.py` — attach rate-limit dependency.
- `services/workbench-api/tests/test_day_13.py`.

## Step-by-Step Execution Flow (YOU vs. Coding Assistant)
- **Phase 1 — [YOU — Manual, 15m]:** Run `make test`. Sketch the Redis sorted-set sliding-window algorithm (`ZREMRANGEBYSCORE`, `ZCARD`, `ZADD`, `EXPIRE`) and define `TENANT_PLANS` quotas (`starter`, `pro`, `enterprise`). Fill in Architect Notes below.
- **Phase 2 — [CODING ASSISTANT — Plan & Build, 60m]:** Paste Template 2 (`day-13.md`) → approve Plan → assistant adds `TENANT_PLANS` in `config.py`, `TenantRateLimiter` in `middleware/rate_limit.py`, attaches it to `/run` and `/chat`, and writes `test_day_13.py` against real Redis DB `1`. **[YOU — Review Diff]:** Check `rate_limit.py` to confirm operations are atomic (pipeline/Lua), keys are prefixed `tenant:{tenant_id}:...`, and `429` includes `Retry-After`.
- **Phase 3 — [YOU — Break, Verify & Commit, 45m]:** Run `make test` (verify noisy `tenant_a` gets `429` while `tenant_b` gets `200`), inspect live keys with `docker exec -it workbench-redis redis-cli KEYS "tenant:*"`, run Adversarial Review, fill reflection, and commit (`day-13: ...`).

## Success Criteria & Verification Test
- [ ] Responses include `X-RateLimit-Limit` and `X-RateLimit-Remaining`; throttled calls return `429` with numeric `Retry-After`.
- [ ] **Verification Test (Noisy Neighbor Isolation):** Blast 20 requests from `tenant_a` (limit=5/min) while `tenant_b` sends 1 request; assert `tenant_a` gets `429` after request 5 while `tenant_b` succeeds (`200`) immediately.

## 15-Min Architect Notes & Day-End Reflection
- **Architect notes:**
- **Day-end 3 bullets:**
