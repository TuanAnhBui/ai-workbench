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

## Step-by-Step Execution Flow (YOU vs. Coding Assistant)
- **Phase 1 — [YOU — Manual, 30m]:** Review your 3-bullet reflections from `day-01.md` … `day-20.md` and run the EPUB **Final Staff-Level Mock Design Review** out loud. Outline the exact real local benchmark numbers (p50/p95/p99 latency, cache-hit speedup, sandbox block proof) and Month 2 squad split (`docs/Q1_DATA_AI_LEAD_ROADMAP.md`) you want in your RFC.
- **Phase 2 — [CODING ASSISTANT — Plan & Build, 75m]:** Ask the assistant to build `services/workbench-api/tests/test_day_21_e2e.py` covering the full 5-step clinical lifecycle end-to-end, run the full suite (`make test`), export final `contracts/openapi.json` (`make openapi`), and draft the initial benchmark tables for `docs/RFC_AI_WORKBENCH.md`.
- **Phase 3 — [YOU — Own the RFC & Live Demo, 75m]:**
  1. [ ] Personally edit & tighten `docs/RFC_AI_WORKBENCH.md` into a crisp **2-page Staff-level Architecture RFC** in your own voice (backed by real numbers from your local run).
  2. [ ] Rehearse your **10-minute Live Clinical Greenlight Demo** in `apps/workbench-web/` from start to finish without touching the DB manually.
  3. [ ] Check off Day 21 in `docs/plan/README.md`, commit & push (`day-21: full clinical E2E demo, final contracts & 2-page architecture RFC`), and open [Q1_DATA_AI_LEAD_ROADMAP.md](../Q1_DATA_AI_LEAD_ROADMAP.md) to plan Month 2 with your 4-person squad!

## Final MVP Definition of Done
- [ ] `make test` passes 100% across all 21 days (`test_day_01.py` through `test_day_21_e2e.py`).
- [ ] Live browser walkthrough in `apps/workbench-web` completes Steps 1–4 cleanly without manual DB tweaks.
- [ ] `docs/RFC_AI_WORKBENCH.md` is complete (~2 pages) with real measured benchmarks.
- [ ] `contracts/` is up to date and ready for your frontend and platform teams.

## Final Reflection
- **Top 3 lessons from the 21-day build:**
- **Next steps for AKS deployment & frontend-team handoff:**
