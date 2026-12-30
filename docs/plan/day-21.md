# Day 21 — End-to-End MVP Demo & 2-Page Architecture RFC

- **Time Budget:** 3 hours (Graduation Demo + RFC Day)
- **Morning Study Bridge:**
  - **YouTube:** None — Graduation Day!
  - **EPUB:** *Final Capstone Synthesis & Architecture RFC* + *Final Mock Design Review: Scale, Safety & Outage Drill*.
- **Goal:** Prove the entire local AI Workbench end-to-end in one automated test + live browser walkthrough, capture real local benchmark numbers, export final contracts for your frontend & platform teams, and write a crisp 2-page Architecture RFC covering your post-MVP AKS rollout.

## Exact Files to Create / Update
- `services/workbench-api/tests/test_day_21_e2e.py` — Full lifecycle E2E test:
  1. Non-tech user uploads `expense_policy_v1.txt` + `expenses_jan.csv`, chats with a mid-chat rule override, packs `WorkflowSpec` (`DRAFT`, with `slug`, `input_schema`, `StepCondition`).
  2. Eval runs → fails intentional break → fixed → passes → `APPROVED`.
  3. Agent drafts `per_diem_currency_converter` (`UNAPPROVED`) → tested in Docker sandbox (and `malicious_tool.py` blocked) → Developer promotes to `APPROVED`.
  4. Non-tech user uploads `expenses_feb.csv` → runs Approved Workflow (using `search_docs`, PII-scrubbed `web_search`, idempotent ticket creation, live SSE stream, cache hit on repeat run, crash-resume check, Admin Audit Log check, and feedback export).
- `docs/RFC_AI_WORKBENCH.md` — Crisp **2-page Architecture RFC** backed by real measured numbers from your local MVP (p50/p95/p99 latency, cache-hit speedup, sandbox escape block proof) + **Post-MVP AKS & Unified Platform Integration Plan** (API vs. KEDA-scaled `workbench-worker` pods, Azure Container Apps Dynamic Sessions sandbox swap, `AzureBlobStore` swap, MCP/internal API + `web_search` egress governance, dedicated `/workflows/:slug` Frontend Handoff via `contracts/openapi.json`, `auth/provider.py` SSO swap, `events.schema.json` Event Hubs/Kafka bridge, and v2 PostgreSQL RLS rollout).
- Final contract exports: `contracts/openapi.json` (`make openapi`), `contracts/workflow_spec.schema.json`, `contracts/events.schema.json`.

## Final MVP Definition of Done
- [ ] `make test` passes 100% across all 21 days (`test_day_01.py` through `test_day_21_e2e.py`).
- [ ] Live browser walkthrough in `apps/workbench-web` completes Steps 1–4 cleanly without manual DB tweaks.
- [ ] `docs/RFC_AI_WORKBENCH.md` is complete (~2 pages) with real measured benchmarks.
- [ ] `contracts/` is up to date and ready for your frontend and platform teams.

## Final Reflection
- **Top 3 lessons from the 21-day build:**
- **Next steps for AKS deployment & frontend-team handoff:**
