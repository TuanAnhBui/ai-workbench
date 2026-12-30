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

## Success Criteria & Verification Test
- [ ] Responses include `X-RateLimit-Limit` and `X-RateLimit-Remaining`; throttled calls return `429` with numeric `Retry-After`.
- [ ] **Verification Test (Noisy Neighbor Isolation):** Blast 20 requests from `tenant_a` (limit=5/min) while `tenant_b` sends 1 request; assert `tenant_a` gets `429` after request 5 while `tenant_b` succeeds (`200`) immediately.

## 15-Min Architect Notes & Day-End Reflection
- **Architect notes:**
- **Day-end 3 bullets:**
