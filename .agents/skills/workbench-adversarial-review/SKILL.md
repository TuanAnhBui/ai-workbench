---
name: workbench-adversarial-review
description: >-
  Perform a skeptical Staff Distributed Systems & AI Security Engineer audit of
  the current git diff against AGENTS.md and DDIA/AI Engineering guarantees.
  Use at the end of every build day (Manual Break & Verify phase) or after any
  High-Touch Agent task to catch mocked-away guarantees, missing tenant_id filters,
  race conditions, or security/PHI leaks.
---

# Workbench Adversarial Review

Act as a skeptical Staff Distributed Systems & AI Security Engineer auditing `git diff` (staged + unstaged changes).

## Step 1: Inspect the Diff
Run `git status --short` and `git diff` (plus inspect untracked test/service files) to examine every changed line.

## Step 2: Audit Against 6 Non-Negotiable Checks
1. **No Mocked-Away Guarantees:** Did any `pytest` test mock Postgres, `pgvector`, Redis, SQL transactions, fencing tokens, or Docker sandboxing instead of exercising the real local service? *(Only `LLM_MOCK_MODE=true` for external LLM/search calls is permitted.)*
2. **Airtight Multi-Tenant Isolation:** Does every new DB model inherit `TenantMixin` (`tenant_id NOT NULL`)? Does every SQL query, RAG CTE, and Redis key (`tenant:{tenant_id}:...`) filter strictly by `tenant_id`?
3. **Strict Layering & Identity Seam:** Are `routers/` thin (no raw SQL, no direct `request.headers` reads—only `get_identity` / `require_role`, never returning raw ORM models)?
4. **Concurrency & State-Machine Safety:** Are optimistic locks (`WHERE version_lock = :expected`), idempotency keys (`ON CONFLICT DO NOTHING`), fencing tokens (`WHERE fencing_token = :token`), and SME-First approval transitions enforced atomically in Postgres rather than Python `if` checks?
5. **AI & Sandbox Security:** Are all LLM calls routed through `llm/client.py` / `llm/gateway.py`? Are unapproved tools isolated with `--network=none --read-only --memory=256m --cpus=0.5 --pids-limit=64 --user 65534:65534` and empty env? Is any synthetic PHI/secret leaked in logs or outbound queries?
6. **Contract & Scope Hygiene:** Are Pydantic response models & HTTP status codes (`400`, `401`, `403`, `404`, `409`, `422`, `429`) explicit, and did the diff stay strictly inside today's task scope?

## Step 3: Output Format
- List **only concrete, verifiable issues** grouped by severity (`[BLOCKER]`, `[WARN]`) with exact `file:line` references and a 1-line fix.
- If zero issues exist, explicitly confirm each of the 6 checks passed with brief evidence (file/test names inspected).
