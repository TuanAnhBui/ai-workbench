# Q1 Data & AI Lead Roadmap — Months 2 & 3 (Post-MVP Horizon)

> **Status:** Parked as your North Star. Do **not** build any of this during Month 1—focus 100% on completing [Month 1 (Days 1–21)](plan/README.md) first, then revisit this document on Day 21 to turn Month 2 into a concrete squad sprint plan.

---

## 1. The 90-Day Arc (From Solo MVP to Production Data & AI Lead)

- **Month 1 (Days 1–21) — Solo Seed Engine (Local v1 MVP):**
  Master *AI Engineering* + *DDIA* + spec-first AI-assisted engineering by personally building, breaking, and benchmarking the local **Clinical Specialist AI Workbench**—complete with clean AKS, MCP, workflow-page, RLS, and usage seams.
- **Month 2 (Days 22–42) — Production AKS, Data Platform & Internal Clinical Pilot (With Your 4-Person Squad):**
  Use the Month 1 demo + RFC to greenlight your team (**2 GenAI Devs, 1 Data Engineer, 1 Fullstack Dev**). Upgrade every Month 1 local seam into production AKS + Bronze/Silver/Gold Lakehouse + live Clinical Pilot.
- **Month 3 (Days 43–63) — Advanced AI/Data Systems, Scale Reliability & Technical Leadership:**
  Level up deep Data & AI Lead craft—multi-agent fan-out, eval science & SME-judge calibration, self-hosted vLLM inference math, orchestrated data reproducibility, chaos/load game days, adversarial AI red-teaming, and platform golden paths.

---

## 2. How Month 2 Builds 100% on Month 1's Seams (Zero Thrown-Away Code)

| Built in Month 1 (Local v1) | Seam Left Ready | Upgraded in Month 2 (Production) |
| :--- | :--- | :--- |
| FastAPI + `worker.py` (Days 1, 18) | Stateless API + standalone worker CLI | Deployed on **AKS** as `workbench-api` (HPA) + `workbench-worker` (KEDA) |
| `LocalBlobStore` (Day 1) | `BlobStore` interface | Swapped to **`AzureBlobStore`** |
| Header auth (`auth/provider.py`, Day 1) | `IdentityProvider` dependency | Swapped to **Entra ID / OIDC JWT** (1-file swap) |
| `DockerSandboxRunner` (Day 16) | `SandboxRunner` interface | Swapped to **Azure Container Apps Dynamic Sessions** (or K8s gVisor Jobs) |
| App-level `tenant_id` (Day 12) | `get_db_session(identity)` hook | Activates **PostgreSQL Row-Level Security (RLS)** (`SET LOCAL app.current_tenant_id`) |
| `ToolAdapter` `http_api`/`mcp_tool` stub (Day 10) | Uniform `ToolAdapter` protocol | Connects **real company MCP / Knowledge Base APIs** |
| `contracts/openapi.json` + `/workflows/:slug` (Day 2) | Schema-driven workflow pages | Built into **branded production UI** by Fullstack / Frontend |
| `contracts/events.schema.json` + Redis Streams (Day 19) | Standard platform event envelope | Bridged to **Event Hubs / Kafka → Bronze/Silver/Gold Lakehouse (dbt)** |
| `export_dataset.py` + `ModelGateway` + SME edits (Days 11, 14, 20) | Clean JSONL exporter + central router | Real **prompt/LoRA distillation + shadow-deploy** cutting LLM cost 5–10× |
| `TenantPlan` metering + `step_metrics` (Days 4, 13) | Per-tenant usage & token counters | Drives **AI FinOps & unit-economics dashboard** |

---

## 3. Recommended Companion Reading for Months 2–3
- **Data Engineering:** *Fundamentals of Data Engineering* (Joe Reis & Matt Housley) — Data lifecycle, Lakehouse, ingestion, transformation, data contracts, governance.
- **Technical Leadership:** *The Staff Engineer's Path* (Tanya Reilly) — Architecture strategy, RFCs/ADRs, cross-team alignment, leading without micromanaging.

---

## 4. Month 2 Plan (Days 22–42): Production AKS, Data Platform & Clinical Pilot

### Week 4 (Days 22–28): Production AKS, Enterprise Security & Branded UI Integration
- **Days 22–23 — Containerization & AKS Deployment:** Multi-stage Dockerfiles, Helm/Kustomize manifests, `workbench-api` (HPA on HTTP) + `workbench-worker` (KEDA on queue depth), `AzureBlobStore`, Key Vault / Managed Identity.
- **Day 24 — Production Sandbox & Real Auth:** Swap `DockerSandboxRunner` → **Azure Container Apps Dynamic Sessions**; swap `auth/provider.py` → **Entra ID / OIDC JWT**.
- **Day 25 — Database-Enforced Multi-Tenancy:** Activate **PostgreSQL RLS** + run cross-tenant isolation penetration tests.
- **Day 26 — CI/CD Eval Gate & Observability:** GitHub Actions blocking merges on eval regressions; OpenTelemetry tracing + Prometheus/Grafana SLO alerts (`p95`, error rate, token spikes).
- **Days 27–28 — Branded UI Integration & Live MCP / Clinical Connectors:** Ship `/workflows/:slug` clinical pages, SME Review Inbox, Dev Tool Queue, Users/Roles UI, and wire 1–2 real internal company MCP/Knowledge Base servers plus direct `clinical_literature_search` (NCBI PubMed + openFDA) alongside self-hosted SearXNG.

### Week 5 (Days 29–35): The Data Platform & Lakehouse Layer
- **Days 29–30 — Event Streaming to Lakehouse (Bronze):** Bridge `contracts/events.schema.json` (Redis Streams → Azure Event Hubs / Kafka) into **Bronze** (Parquet / Iceberg / Delta Lake).
- **Days 31–32 — Medallion Modeling (`Bronze → Silver → Gold`) with dbt:**
  - *Silver:* Deduplicated, PHI-scrubbed, schema-enforced clinical extractions & run logs.
  - *Gold:* (1) Clinical Annotation Accuracy & SME Override Mart, (2) Per-Tenant Cost & FinOps Mart, (3) Workflow Reliability SLA Mart.
- **Days 33–34 — Data Contracts, Quality & End-to-End Lineage:** Automated schema/freshness/clinical-range quality tests + full lineage tracing every Gold clinical row back to `(SOP version → Workflow version → Model version → Approving SME/Dev)`.
- **Day 35 — Clinical Governance & Compliance Pack:** Document Azure OpenAI zero-retention BAA, PHI masking/handling, encryption, retention/deletion SLAs, and audit controls.

### Week 6 (Days 36–42): Closed-Loop Optimization & Live Clinical Pilot
- **Days 36–37 — Real Distillation / Optimization Experiment:** Use exported annotations + SME corrections to run a real **DSPy prompt optimization or LoRA/small-model distillation** experiment and **shadow-deploy** inside `ModelGateway` to benchmark accuracy vs. 5–10× cost reduction.
- **Day 38 — Online Eval & Drift Monitoring:** Track **SME override/edit rate** as the primary clinical quality KPI with drift alerting.
- **Day 39 — AI FinOps Dashboard:** True cost-per-clinical-batch metrics (LLM tokens + sandbox compute + storage + search).
- **Days 40–41 — Live Clinical Specialist Pilot:** Run structured pilot with 3–5 Clinical Specialists + 1 Lead SME measuring *hours saved*, *annotation agreement*, and *SME review turnaround*.
- **Day 42 — Month 2 Executive Readout:** Present real pilot ROI, platform SLOs, and Month 3 scale priorities.

---

## 5. Month 3 Plan (Days 43–63): Advanced Systems, Scale Reliability & Leadership

### Week 7 (Days 43–49): Advanced AI Systems, Eval Science & Inference Serving
- **Days 43–44 — Multi-Agent Orchestration & Parallel Fan-Out:** Hierarchical specialist agents (*Extractor* + *Guideline Verifier* + *Deterministic Normalizer*) with parallel fan-out/fan-in over 500+ clinical notes and deterministic conflict resolution.
- **Days 45–46 — Evaluation Science & Judge Calibration:** Measure **Cohen's Kappa (inter-rater agreement)** between Lead Clinical SME and LLM Judge; curate versioned **Golden Eval Sets**; build an automated **model-upgrade canary harness**.
- **Days 47–49 — Self-Hosted Inference & GPU/Latency Math:** Benchmark an open-weights model via **vLLM** (PagedAttention, continuous batching, guided JSON decoding, KV prefix caching, quantization) behind `ModelGateway`—learning TTFT, TPOT, GPU VRAM/KV-cache math, and build-vs-buy economics hands-on.

### Week 8 (Days 50–56): Production Data Orchestration, Scale & AI Red-Teaming
- **Days 50–51 — Orchestrated Data Freshness & Reproducibility:** Use **Dagster / Airflow / Prefect** to keep Hybrid RAG indexes, Gold clinical marts, and eval datasets fresh with **idempotent backfills**, zero-downtime schema evolution, and **point-in-time reproducibility**.
- **Days 52–53 — Scale Load Testing, Capacity Planning & Chaos Game Day:** Run **k6 / Locust** load tests against AKS—tuning PgBouncer, `pgvector` HNSW recall-vs-latency at 1M+ chunks, KEDA worker autoscaling, Redis eviction policies, and a real backup/failover game day.
- **Days 54–56 — Adversarial AI Red-Teaming & Continuous Security Evals:** Red-team against **indirect prompt injection hidden inside uploaded clinical PDFs/notes**, tool-chaining privilege escalation, sandbox escapes, and cross-tenant RLS probes—codifying every finding as an automated CI security test.

### Week 9 (Days 57–63): Force-Multiplier Leadership & Q1 Closeout
- **Days 57–58 — Platform Golden Paths & DX:** Package reusable templates/SDKs so any engineer can ship a new MCP tool, clinical workflow, or dbt data product in 30 minutes with evals, guardrails, RBAC, tracing, and lineage wired by default.
- **Days 59–60 — Architecture Decision Records (ADRs) & Review Standards:** Write formal ADRs for major tradeoffs (`pgvector` vs. dedicated vector DB; custom worker vs. Temporal; frontier API vs. vLLM; RLS vs. DB-per-tenant) and establish team **Design Review & Blameless Postmortem** norms.
- **Days 61–63 — Q1 Data & AI Technical Strategy:** Deliver your Q1 Strategy & Operating Model covering unified platform architecture, clinical/reliability SLOs, AI FinOps/capacity planning, team topology, and Q2 technical bets.

---

## 6. Managing Your 4-Person Squad (2 GenAI Devs, 1 DE, 1 Fullstack)

### Parallel Ownership Map (Starting Day 22)

| Squad Role | Month 2 Ownership | Month 3 Ownership |
| :--- | :--- | :--- |
| **Fullstack Dev (1)** | Branded `/workflows/:slug` clinical pages, SME Review Inbox, Dev Tool Queue, Users/Roles UI, SSO/OIDC frontend against `contracts/openapi.json` & SSE. | Scheduled runs UI, Template Gallery UI, Excel/PDF export UX, reusable UI golden paths. |
| **GenAI Dev #1** | Production `ModelGateway` (Azure OpenAI BAA, caching, routing), Hybrid RAG tuning on real clinical guidelines, live MCP connectors, CI/CD Eval Gate. | Multi-agent parallel fan-out, SME-Judge calibration (Cohen's Kappa), AI Red-Teaming & indirect prompt-injection defenses. |
| **GenAI Dev #2** | Production `SandboxRunner` (ACA Dynamic Sessions), KEDA-scaled `workbench-worker`, PHI/PII guardrails, pilot clinical workflows. | Prompt/LoRA distillation + vLLM shadow benchmarking, automated model-upgrade canary pipeline. |
| **Data Engineer (1)** | Event Hubs/Kafka bridge from `contracts/events.schema.json`, Bronze → Silver → Gold Lakehouse (dbt), Data Contracts/Quality, Clinical Lineage, FinOps mart. | Dagster/Airflow incremental orchestration, idempotent backfills, point-in-time reproducibility, Postgres/`pgvector` scale tuning (1M+ chunks). |
| **YOU (Data & AI Lead)** | **~30% Hands-On / ~70% Lead:** Own hardest cross-cutting seams (AKS security, Postgres RLS, contracts), RFCs/ADRs, critical PR reviews, Clinical Pilot partnership with Lead SME, stakeholder ROI updates. | Chaos/Load Game Day, HIPAA/Security Governance Pack, Golden Path & `AGENTS.md` team standards, Design Reviews/Postmortems, Q2 Strategy & hiring bar. |

### Four Daily/Weekly Leadership Habits to Practice
1. **Contract-First Delegation:** Lock the interface contract first (`openapi.json`, `events.schema.json`, dbt Gold schema, eval thresholds), then let each engineer own their vertical slice end-to-end.
2. **Protect 25–30% Hands-On Time on Hard Seams (Never Critical-Path CRUD):** Personally own architectural spikes & tricky shared foundations (RLS, fencing/idempotency, vLLM spike, chaos harness) so you stay technically sharp without bottlenecking feature delivery.
3. **Weekly 30-Min Metrics & Architecture Review:** Review 4 live KPIs together every week—*(1) SME override/edit rate, (2) p95 latency, (3) cost per clinical batch, (4) eval regression status*—plus 1 tough ADR tradeoff.
4. **Scale Your AI-Assisted Engineering Playbook Across the Squad:** Share `AGENTS.md` and [AI_WORKFLOW_PLAYBOOK.md](AI_WORKFLOW_PLAYBOOK.md) on Day 22 so all 4 engineers follow the same spec-first, no-mocked-guarantees workflow.

---

## 7. Day 21 Greenlight Pitch Checklist (Unlocking Your Squad for Month 2)
When you complete Month 1 Day 21, prepare these 3 artifacts to win leadership + clinical sponsorship for Month 2:
- [ ] **10-Min Live Clinical Demo:** Upload synthetic clinical SOP → auto-packed steps → Lead SME approval → Developer sandbox test & tool promotion → batch run with live SSE, PHI masking, and clinical audit trail.
- [ ] **2-Page Architecture RFC (`docs/RFC_AI_WORKBENCH.md`):** Backed by real Month 1 numbers (p50/p95/p99 latency, cache-hit speedup, sandbox block proof, zero retired-guideline leakage).
- [ ] **1-Page Month 2 Squad Execution Plan:** Using Section 6 above to show exact parallel ownership for your 2 GenAI Devs, 1 DE, and 1 Fullstack Dev + expected Month 2 pilot outcomes.
