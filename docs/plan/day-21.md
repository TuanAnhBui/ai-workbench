# Day 21 — End-to-End MVP Demo & 2-Page Architecture RFC

- **Time Budget:** 3 hours (Graduation Demo + RFC Day)
- **Morning Study Bridge:**
  - **YouTube:** None — Graduation Day!
  - **EPUB:** *Final Capstone Synthesis & Architecture RFC* + *Final Mock Design Review: Scale, Safety & Outage Drill*.
- **Goal:** Prove the entire local AI Workbench end-to-end in one automated test + live browser walkthrough, capture real local benchmark numbers, export final contracts for your frontend & platform teams, and write a crisp 2-page Architecture RFC covering your post-MVP AKS rollout.

## Exact Files to Create / Update
- `services/workbench-api/tests/test_day_21_e2e.py` — Full clinical lifecycle E2E test (100% synthetic data):
  1. Clinical Specialist (`user`) uploads `clinical_sop_v1.txt` + `clinical_notes_batch1.csv` (or uses `POST /workflows/from-sop`), packs `WorkflowSpec` (`DRAFT`, with `slug`, `input_schema`, `matched_tools`, `missing_tools: ["dosage_unit_normalizer"]`, and SME `human_review` condition).
  2. Eval runs → fails intentional break → fixed → passes (`schema_errors=0`, `rubric >= 4.0`).
  3. **Lead SME (`sme`)** reviews and approves workflow steps → transitions to `PENDING_DEV_REVIEW` and queues a developer review request for `dosage_unit_normalizer`.
  4. **Developer (`developer`)** drafts/tests `dosage_unit_normalizer` in Docker sandbox (and `malicious_tool.py` is blocked) → promotes tool to `APPROVED` → workflow automatically flips to **`APPROVED`**.
  5. Clinical Specialist uploads `clinical_notes_batch2.csv` → runs Approved Workflow (using Hybrid RAG `search_docs`, PHI-scrubbed `web_search`, live SSE stream, intermediate SME `human_review` confirmation, cache hit on repeat run, crash-resume check, Admin Audit Log verifying `(user, workflow_version, approving_sme, tool_version, approving_developer)`, and feedback export).
- `docs/RFC_AI_WORKBENCH.md` — Crisp **2-page Architecture RFC** backed by real measured numbers from your local MVP (p50/p95/p99 latency, cache-hit speedup, sandbox escape block proof) + **Post-MVP Clinical Production, AKS & SaaS Roadmap** (HIPAA/PHI zero-retention Azure OpenAI BAA endpoints, API vs. KEDA-scaled `workbench-worker` pods, Azure Container Apps Dynamic Sessions sandbox swap, `AzureBlobStore` swap, MCP/internal API + `web_search` egress governance, dedicated `/workflows/:slug` Frontend Handoff via `contracts/openapi.json`, `auth/provider.py` SSO swap, `events.schema.json` Event Hubs/Kafka bridge, v2 PostgreSQL RLS, and SaaS subscription billing built on `TenantPlan` metering).
- Final contract exports: `contracts/openapi.json` (`make openapi`), `contracts/workflow_spec.schema.json`, `contracts/events.schema.json`.

## Final MVP Definition of Done
- [ ] `make test` passes 100% across all 21 days (`test_day_01.py` through `test_day_21_e2e.py`).
- [ ] Live browser walkthrough in `apps/workbench-web` completes Steps 1–4 cleanly without manual DB tweaks.
- [ ] `docs/RFC_AI_WORKBENCH.md` is complete (~2 pages) with real measured benchmarks.
- [ ] `contracts/` is up to date and ready for your frontend and platform teams.

## Final Reflection
- **Top 3 lessons from the 21-day build:**
- **Next steps for AKS deployment & frontend-team handoff:**
