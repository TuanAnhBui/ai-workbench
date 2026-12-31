---
name: workbench-task-runner
description: >-
  Execute a single numbered Coding Assistant task (e.g., T2, T3, T4) from
  docs/plan/day-XX/agent-tasks.md following strict Spec-Driven Development,
  AGENTS.md guardrails, Plan-First approval, and real Postgres/Redis/Docker verification.
  Use whenever the user asks to run or implement a task from agent-tasks.md.
---

# Workbench Task Runner

Follow this exact procedure whenever executing a numbered task (`T<N>`) from `docs/plan/day-XX/agent-tasks.md`:

## Step 1: Load Required Context (Read Before Planning)
Read these three files first:
1. `AGENTS.md` (repo-wide non-negotiable engineering rules)
2. `docs/plan/day-XX/guide.md` (check the user's **My Design Decisions** section for manual overrides or edge cases)
3. `docs/plan/day-XX/agent-tasks.md` (read **only** the requested Task `T<N>` section)

If the task touches `apps/workbench-web/` (HTML/CSS/React/SSE/forms), also read and follow the installed `modern-web-guidance` skill.

## Step 2: Plan-First Gate (Stop Before Editing)
Present a concise plan covering:
- Exact files to create or modify (must match Task `T<N>` scope strictly—do NOT leak into `T<N+1>` or future days).
- Key schema/migration/API contract choices.
- Exact verification command(s) that will prove Task `T<N>`'s pass criteria against real local services (`workbench_test` Postgres, Redis DB `1`, or Docker).

**STOP and wait for user approval** before creating or modifying any code files.

## Step 3: Implement Strictly Within Task Scope
After approval:
- Enforce 4-layer separation (`routers/` thin → `services/` domain logic → `db/models.py` storage; API payloads in `schemas/`).
- Enforce `IdentityContext` via `workbench_api.auth.provider.get_identity` and strict `tenant_id` scoping on every DB query, RAG search, and Redis key.
- Route all LLM calls through `workbench_api/llm/client.py` (Days 1–13) or `workbench_api/llm/gateway.py` (Day 14+).
- Never mock away Postgres, `pgvector`, Redis, optimistic locking, fencing tokens, or Docker sandboxing when testing those guarantees (only `LLM_MOCK_MODE=true` is allowed for deterministic LLM/search tests).

## Step 4: Verify & Report
1. Run the exact verification command(s) listed in Task `T<N>`.
2. Report:
   - Exact files created/modified
   - Exact command(s) run and pass/fail output
   - The 2–3 critical files the user should manually diff-review before moving to the next task
