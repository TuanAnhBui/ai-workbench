# AI Workbench — 21-Day Master Build Tracker

Each day is a **self-contained worksheet** (`day-01.md` … `day-21.md`) containing your morning study bridge, exact files/contracts, build checklist, verification tests, manual terminal checks, and space for your 15-minute Architect Notes + 3-bullet Learning Log.

> **Progressive Detail Strategy:** Week 1 (`day-01.md` – `day-07.md`) is written in full implementation detail. Right after completing Day 7 (and Day 14), we enrich the next week's files to match your exact live codebase.

---

## Week 1 — Core Workbench, Eval Gate, Hybrid RAG & Agent Loop *(Deep Detail)*

| Done | Day | Topic | Time | Course Chapters | Plan File |
| :---: | :---: | :--- | :---: | :--- | :--- |
| [ ] | **Day 1** | Service Skeleton, Pluggable Identity & Chat/Upload API | 3h | AI Eng Ch. 1 | [day-01.md](day-01.md) |
| [ ] | **Day 2** | Dual Packer: Chat & SOP-to-Workflow (`from-sop`, `missing_tools`, `slug`) | 2h | AI Eng Ch. 2 | [day-02.md](day-02.md) |
| [ ] | **Day 3** | Eval Harness Foundation (Deterministic + LLM Judge) | 2h | AI Eng Ch. 3 + Drill 1 | [day-03.md](day-03.md) |
| [ ] | **Day 4** | Latency Percentiles (`p50`/`p95`/`p99`) & Observability | 2h | DDIA Ch. 1–2 | [day-04.md](day-04.md) |
| [ ] | **Day 5** | Pre-Approval Eval Gate & SME-First Approval (`DRAFT` → `PENDING_DEV_REVIEW`/`APPROVED`) | 2h | AI Eng Ch. 4 + Drill 2 | [day-05.md](day-05.md) |
| [ ] | **Day 6** | Multi-Model Postgres Schema & Hybrid RAG (`pgvector` + `tsvector` RRF) | 3h | DDIA Ch. 3 | [day-06.md](day-06.md) |
| [ ] | **Day 7** | Bounded Tool-Calling Agent Executor + `web_search` | 3h | AI Eng Ch. 5–6 + Drill 3 | [day-07.md](day-07.md) |

---

## Week 2 — Trace Split, Versioning, Scale & Model Gateway *(Enrich After Day 7)*

| Done | Day | Topic | Time | Course Chapters | Plan File |
| :---: | :---: | :--- | :---: | :--- | :--- |
| [ ] | **Day 8** | Control Plane vs. Async Append-Only Trace Store | 2h | DDIA Ch. 4 | [day-08.md](day-08.md) |
| [ ] | **Day 9** | Trace Viewer & Finetuning-Readiness Classifier | 2h | AI Eng Ch. 7 + Drill 4 + Midpoint Mock | [day-09.md](day-09.md) |
| [ ] | **Day 10** | Immutable Tool Registry (`v1`/`v2`, `global`/`tenant` Scope, HTTP/MCP Adapters) | 2h | DDIA Ch. 5 | [day-10.md](day-10.md) |
| [ ] | **Day 11** | Automated PII-Redacted & Deduplicated Dataset Export | 2h | AI Eng Ch. 8 + Drill 5 | [day-11.md](day-11.md) |
| [ ] | **Day 12** | Multi-Tenant Isolation, Primary-Read Consistency & v2 RLS Hook | 2h | DDIA Ch. 6 | [day-12.md](day-12.md) |
| [ ] | **Day 13** | Tenant Partitioning, `TenantPlan` Metering & Redis Rate Limiting | 2h | DDIA Ch. 7 | [day-13.md](day-13.md) |
| [ ] | **Day 14** | Unified Model Gateway, Prefix Caching & Redis Cache | 2h | AI Eng Ch. 9 + Drill 6 | [day-14.md](day-14.md) |

---

## Week 3 — Concurrency, Docker Sandbox, Durability, Streams & Demo *(Enrich After Day 14)*

| Done | Day | Topic | Time | Course Chapters | Plan File |
| :---: | :---: | :--- | :---: | :--- | :--- |
| [ ] | **Day 15** | Optimistic Concurrency Control & Idempotent Write Tools | 2h | DDIA Ch. 8 | [day-15.md](day-15.md) |
| [ ] | **Day 16** | Docker Sandbox, Dev Review Queue & Tool Promotion (`PENDING_DEV_REVIEW` → `APPROVED`) | 3h | AI Eng Ch. 10 + Epilogue + Drill 7 | [day-16.md](day-16.md) |
| [ ] | **Day 17** | Guardrails, PHI/PII Masking (`web_search`/LLM), Monotonic Clocks & SME Review | 2h | AI Eng Ch. 10 + DDIA Ch. 9 | [day-17.md](day-17.md) |
| [ ] | **Day 18** | Durable Step Checkpointing, Fencing Tokens & `workbench-worker` | 3h | DDIA Ch. 10 + Drill 8 | [day-18.md](day-18.md) |
| [ ] | **Day 19** | Redis Streams, Live SSE Progress UI & Analytics Consumer | 3h | DDIA Ch. 11–12 | [day-19.md](day-19.md) |
| [ ] | **Day 20** | Users/Roles UI, Clinical Audit Trail, Stream Replay & Feedback Loop | 2h | DDIA Ch. 13–14 + Drill 9 | [day-20.md](day-20.md) |
| [ ] | **Day 21** | End-to-End MVP Demo & 2-Page Architecture RFC | 3h | Final Synthesis & Mock Review | [day-21.md](day-21.md) |
