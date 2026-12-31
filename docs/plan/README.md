# AI Workbench — 21-Day Master Build Tracker

> **Interactive Mission Control (Zero Setup — Works Offline in Chrome/Edge):** Open [`project-management/workbench-dashboard.html`](../../project-management/workbench-dashboard.html) to click any Day (`Day 1`–`21`), zoom **L0 (4 Pillars) → L1 (Components) → L2 (Deep Internals) → Full Expanded Map**, check off tasks/days (turning completed boxes green), and view each day's capabilities & test packs.

> **Always Start With The Big Picture:** Open [VISUAL_ARCHITECTURE_MAP.md](../VISUAL_ARCHITECTURE_MAP.md) to see the static Mermaid diagrams and "What Breaks Without Today?" story.

> **Spec-Driven Two-File Pattern (Week 1 Ready Now):** Each day splits cleanly into:
> - **`guide.md` (FOR YOU):** Day Objective, Course Theory Bridge, Task Map (`T1`–`T5`), **Your Manual Tasks** (`T1` Design, Diff Review Gates, `T5` Break & Verify) with acceptance criteria, Skills to use, and Day-End Reflection.
> - **`agent-tasks.md` (FOR CODING ASSISTANT):** Self-contained vertical Task Specs (`T2`, `T3`, `T4`) executed **one task at a time** via the `workbench-task-runner` skill.
>
> **Progressive Detail Strategy:** Week 1 (`day-01/` – `day-07/`) is written in full Spec-Driven two-file detail. Right after Day 7 (and Day 14), we split and enrich Weeks 2 and 3 into the exact same `guide.md` + `agent-tasks.md` format based on your live codebase.

---

## Week 1 — Core Workbench, Eval Gate, Hybrid RAG & Agent Loop *(Spec-Driven Deep Detail)*

| Done | Day | Day Objective | Time | Course Chapters | Your Guide | Agent Tasks |
| :---: | :---: | :--- | :---: | :--- | :--- | :--- |
| [ ] | **Day 1** | Tenant-aware FastAPI service + Postgres/Redis + Chat & Upload + thin React UI | 3h | AI Eng Ch. 1 | [day-01/guide.md](day-01/guide.md) | [day-01/agent-tasks.md](day-01/agent-tasks.md) |
| [ ] | **Day 2** | Dual Packer (Chat + `from-sop`) with `slug`, `if/else`, `human_review` & `missing_tools` | 2h | AI Eng Ch. 2 | [day-02/guide.md](day-02/guide.md) | [day-02/agent-tasks.md](day-02/agent-tasks.md) |
| [ ] | **Day 3** | Automated Eval Harness (Deterministic + LLM Judge) & immutable `EvalReport` | 2h | AI Eng Ch. 3 + Drill 1 | [day-03/guide.md](day-03/guide.md) | [day-03/agent-tasks.md](day-03/agent-tasks.md) |
| [ ] | **Day 4** | Latency Middleware, `StepTimer` & Postgres `p50`/`p95`/`p99` Percentiles | 2h | DDIA Ch. 1–2 | [day-04/guide.md](day-04/guide.md) | [day-04/agent-tasks.md](day-04/agent-tasks.md) |
| [ ] | **Day 5** | Pre-Approval Eval Gate & SME-First Approval (`DRAFT` → `PENDING_DEV_REVIEW`/`APPROVED`) | 2h | AI Eng Ch. 4 + Drill 2 | [day-05/guide.md](day-05/guide.md) | [day-05/agent-tasks.md](day-05/agent-tasks.md) |
| [ ] | **Day 6** | Multi-Model Postgres Schema & Hybrid RAG (`pgvector` + `tsvector` RRF + Retirement) | 3h | DDIA Ch. 3 | [day-06/guide.md](day-06/guide.md) | [day-06/agent-tasks.md](day-06/agent-tasks.md) |
| [ ] | **Day 7** | Bounded Tool-Calling Executor (`max_steps=8`), 6 Typed Tools + SearXNG `web_search` | 3h | AI Eng Ch. 5–6 + Drill 3 | [day-07/guide.md](day-07/guide.md) | [day-07/agent-tasks.md](day-07/agent-tasks.md) |

---

## Week 2 — Trace Split, Versioning, Scale & Model Gateway *(Split to 2-File Detail After Day 7)*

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

## Week 3 — Concurrency, Docker Sandbox, Durability, Streams & Demo *(Split to 2-File Detail After Day 14)*

| Done | Day | Topic | Time | Course Chapters | Plan File |
| :---: | :---: | :--- | :---: | :--- | :--- |
| [ ] | **Day 15** | Optimistic Concurrency Control & Idempotent Write Tools | 2h | DDIA Ch. 8 | [day-15.md](day-15.md) |
| [ ] | **Day 16** | Docker Sandbox, Dev Review Queue & Tool Promotion (`PENDING_DEV_REVIEW` → `APPROVED`) | 3h | AI Eng Ch. 10 + Epilogue + Drill 7 | [day-16.md](day-16.md) |
| [ ] | **Day 17** | Guardrails, PHI/PII Masking (`web_search`/LLM), Monotonic Clocks & SME Review | 2h | AI Eng Ch. 10 + DDIA Ch. 9 | [day-17.md](day-17.md) |
| [ ] | **Day 18** | Durable Step Checkpointing, Fencing Tokens & `workbench-worker` | 3h | DDIA Ch. 10 + Drill 8 | [day-18.md](day-18.md) |
| [ ] | **Day 19** | Redis Streams, Live SSE Progress UI & Analytics Consumer | 3h | DDIA Ch. 11–12 | [day-19.md](day-19.md) |
| [ ] | **Day 20** | Users/Roles UI, Clinical Audit Trail, Stream Replay & Feedback Loop | 2h | DDIA Ch. 13–14 + Drill 9 | [day-20.md](day-20.md) |
| [ ] | **Day 21** | End-to-End MVP Demo & 2-Page Architecture RFC | 3h | Final Synthesis & Mock Review | [day-21.md](day-21.md) |
