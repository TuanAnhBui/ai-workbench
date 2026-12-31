# Clinical AI Workbench — Visual Architecture Map (The Big Picture)

> **How to use this page:** Open this diagram at the start of every day. You do **not** need to know how to design all of this on Day 0—you learn *why* each box exists on the exact day you read that chapter, watch the naive version break, and install today's box into the picture.

---

## 1. The Complete North Star Picture (Every Box Mapped to Its Day)

```mermaid
flowchart TB
    subgraph Clients["1. Users & Browser (Thin Reference UI -> Branded Frontend Team Later)"]
        U["Clinical Specialist (user)<br/>Chat, Upload SOP/Notes, Run Apps"]
        SME["Lead Clinical SME (sme)<br/>Review Steps, Approve Workflows, HITL Review"]
        DEV["Developer (developer)<br/>Sandbox-Test & Promote Drafted Tools"]
        ADM["Admin (admin)<br/>Users/Roles, Latency, Audit Logs"]
        WEB["apps/workbench-web (Vite + React)<br/>Chat (D1) · Pack (D2) · Eval/Approve (D5)<br/>Runner (D7) · Dev Queue (D16) · Live SSE (D19) · Admin (D20)"]
        U & SME & DEV & ADM --> WEB
    end

    subgraph Edge["2. API Gateway & Protection Layer (workbench-api)"]
        ID["Pluggable Identity & 4-Role RBAC<br/>auth/provider.py (D1 · D12 · D20)"]
        RL["Per-Tenant Rate Limiter & Plan Metering<br/>Redis Sliding Window (D13)"]
        OBS["Latency Middleware & StepTimer<br/>p50 / p95 / p99 Percentiles (D4)"]
        WEB -->|"REST + SSE (/api/v1/workbench)"| ID --> RL --> OBS
    end

    subgraph Control["3. Authoring & Governance (Control Plane — B-Tree Postgres)"]
        CHAT["Chat & File Ingestion<br/>BlobStore seam (D1)"]
        PACK["Dual Packer: Chat + SOP Upload<br/>WorkflowSpec + Tool Gaps (D2)"]
        EVAL["Eval Harness & SME-First Gate<br/>Deterministic + LLM Judge (D3 · D5)"]
        OCC["Optimistic Locking (409 Conflict)<br/>Immutable Tool Registry v1/v2 + MCP (D10 · D15)"]
        OBS --> CHAT --> PACK --> EVAL --> OCC
    end

    subgraph Runtime["4. AI Execution, Safety & Durability Engine"]
        EXEC["Bounded Workflow Executor (max_steps=8)<br/>if/else Conditions + SME Review Pause (D7 · D17)"]
        WORK["Durable Checkpointing & Fencing Worker<br/>workbench-worker crash recovery (D18)"]
        GW["Unified Model Gateway + Guardrails<br/>Prefix Cache · Routing · Redis Cache · PHI Masking (D14 · D17)"]
        RAG["Hybrid RAG Engine<br/>pgvector + tsvector RRF + Retirement (D6)"]
        SBOX["Docker Sandbox Runner<br/>--network=none --read-only (D16)"]
        TOOLS["Approved Tools + Idempotent Writes<br/>parse_csv · search_docs · web_search · MCP (D7 · D10 · D15)"]
        OCC --> EXEC
        EXEC <--> WORK
        EXEC --> GW
        EXEC --> TOOLS
        TOOLS --> RAG
        TOOLS --> SBOX
    end

    subgraph Data["5. Storage, Search & Event Plane (100% Local Docker in v1)"]
        PG[("PostgreSQL 16 + pgvector<br/>Control Plane · JSONB · Hybrid RAG<br/>Checkpoints · Audit Log (D1 · D6 · D12 · D18 · D20)")]
        RD[("Redis 7<br/>Rate Limit (D13) · LLM Cache (D14)<br/>Event Streams -> Live SSE & Replay (D19 · D20)")]
        SX["Self-Hosted SearXNG<br/>Local Web Search JSON API (D7)"]
        TRACE["Async Append-Only Trace Store<br/>Distillation Candidates · PII Dataset Export (D8 · D9 · D11)"]
        EXEC --> PG
        RAG --> PG
        GW --> RD
        RL --> RD
        TOOLS --> SX
        EXEC -.->|"Non-blocking queue"| TRACE
        EXEC -.->|"XADD events"| RD
        RD -.->|"Live SSE progress"| WEB
    end
```

---

## 2. How One Clinical Workflow Flows End-to-End (The Product Story)

```mermaid
sequenceDiagram
    actor CS as Clinical Specialist (user)
    participant WB as AI Workbench API
    actor SME as Lead Clinical SME (sme)
    actor DEV as Developer (developer)
    participant SB as Docker Sandbox

    CS->>WB: 1. Upload clinical SOP + sample notes (or chat) [D1-D2]
    WB-->>CS: 2. Draft WorkflowSpec + matched_tools + missing_tools [D2]
    CS->>WB: 3. Run automated Eval Harness (schema + LLM judge) [D3]
    WB-->>SME: 4. Eval passes -> Ready for Lead SME review [D5]
    SME->>WB: 5. SME approves clinical steps [D5]
    alt All tools already APPROVED
        WB-->>CS: Status -> APPROVED (ready to run immediately!)
    else References missing/unapproved tool (e.g. dosage_unit_normalizer)
        WB-->>DEV: Status -> PENDING_DEV_REVIEW (auto-queued for Dev) [D5/D16]
        DEV->>SB: 6. Test drafted Python tool in --network=none sandbox [D16]
        SB-->>DEV: Safe output verified (malicious escape blocked)
        DEV->>WB: 7. Promote tool to APPROVED [D16]
        WB-->>CS: Workflow auto-flips to APPROVED! [D16]
    end
    CS->>WB: 8. Upload new clinical batch & Run [D7/D19]
    WB-->>CS: 9. Stream live step progress via SSE (PHI masked, crash-safe) [D17-D19]
    WB-->>SME: 10. Pause at AWAITING_REVIEW if severe adverse event flagged [D17]
    SME->>WB: 11. Confirm/edit annotation -> Final report + Immutable Audit Log [D17/D20]
```

---

## 3. Watch the System Grow: The 3-Week Evolution

You don't build all of this at once. You build **3 distinct layers of engineering maturity**, one week at a time:

```mermaid
flowchart LR
    W1["WEEK 1 (Days 1-7)<br/>MAKE IT WORK<br/>──────────────<br/>• Chat & File Uploads<br/>• Chat/SOP -> Workflow Packer<br/>• Eval Harness & SME Gate<br/>• Latency p50/p95/p99<br/>• Postgres Hybrid RAG<br/>• Bounded Agent + SearXNG"]
    W2["WEEK 2 (Days 8-14)<br/>MAKE IT SCALE & SAVE COST<br/>──────────────<br/>• Async Trace Store (B-Tree vs LSM)<br/>• Distillation Readiness Classifier<br/>• Immutable v1/v2 Tool Registry + MCP<br/>• PII-Safe Dataset Export<br/>• Multi-Tenant & Primary Reads<br/>• Redis Rate Limiter & Model Gateway"]
    W3["WEEK 3 (Days 15-21)<br/>MAKE IT SURVIVE PRODUCTION<br/>──────────────<br/>• Optimistic Locking & Idempotent Writes<br/>• Docker Sandbox & Dev Promotion<br/>• PHI/PII Guardrails & SME HITL<br/>• Crash-Safe Checkpointing & Fencing<br/>• Redis Streams & Live SSE UI<br/>• Users/Roles, Audit Trail, Stream Replay<br/>• Full E2E Demo & 2-Page RFC"]

    W1 --> W2 --> W3
```

---

## 4. Why Every Single Day Exists (The "What Breaks Without Today?" Story)

Whenever a day feels technical, check this table to see **what real failure you are solving today**:

| Week | Day | What Breaks Without Today? | Architectural Brick You Install Today |
| :---: | :---: | :--- | :--- |
| **W1** | **Day 1** | No workbench, no file context, no clean API/auth boundary | FastAPI service, pluggable `IdentityContext`, `BlobStore`, Chat + Upload UI |
| **W1** | **Day 2** | Messy 20-turn chats & long SOP PDFs can't be repeated reliably | Dual Packer (`pack` + `from-sop`) → strict `WorkflowSpec` + `missing_tools` |
| **W1** | **Day 3** | Probabilistic AI silently drops clinical fields or botches totals | Deterministic + LLM-Judge Eval Harness & immutable `EvalReport` |
| **W1** | **Day 4** | Averages look "fast" while 25%+ of multi-step runs feel painfully slow | Latency middleware, `StepTimer`, Postgres `p50/p95/p99` percentiles |
| **W1** | **Day 5** | Unverified drafts go live, or devs waste time reviewing useless tools | Pre-Approval Eval Gate + **SME-First** approval (`APPROVED` vs `PENDING_DEV_REVIEW`) |
| **W1** | **Day 6** | Stuffing 100-page SOPs blows context, and retired guidelines still leak | Postgres Hybrid RAG (`pgvector` + `tsvector` RRF) + atomic SOP retirement |
| **W1** | **Day 7** | Approved workflows can't run on new batches, or confused agents loop forever | Bounded `WorkflowExecutor` (`max_steps=8`), 6 tools + self-hosted SearXNG |
| **W2** | **Day 8** | Heavy trace logging slows down normal UI reads on the transactional DB | Control Plane vs. Async Append-Only Trace Store (B-Tree vs. LSM lesson) |
| **W2** | **Day 9** | You pay frontier-model prices forever without knowing what's worth distilling | Finetuning/Distillation Readiness Classifier (`GET /admin/candidates`) |
| **W2** | **Day 10** | Updating a tool schema silently breaks 50 saved clinical workflows | Immutable `v1`/`v2` Tool Registry, `global`/`tenant` scope, HTTP/MCP adapters |
| **W2** | **Day 11** | Production traces contain raw secrets/PHI and duplicates—unusable for evals | Automated PII-redacted, deduplicated JSONL Dataset Export CLI |
| **W2** | **Day 12** | Tenant B reads Tenant A's clinical notes, or replica lag breaks approval checks | Strict `tenant_id` scoping + Primary-Read path + v2 Postgres RLS hook |
| **W2** | **Day 13** | One noisy department floods the API and starves every other clinical team | Redis sliding-window per-tenant Rate Limiter + `TenantPlan` metering |
| **W2** | **Day 14** | Repeated Monday-morning batches burn redundant LLM latency & token cost | Unified `ModelGateway` (static prefix layout, fast/strong routing, Redis cache) |
| **W3** | **Day 15** | Concurrent edits overwrite each other; double-clicks fire duplicate emails/tickets | Atomic Optimistic Locking (`409`) + Idempotent Write-Action Wrapper |
| **W3** | **Day 16** | AI-drafted custom Python tools could exfiltrate data or read host env secrets | Locked-down Docker Sandbox (`--network=none --read-only`) + Dev Queue UI |
| **W3** | **Day 17** | Prompt injections hijack tools; raw PHI leaves to LLM/search; wall clocks drift | Injection block, reversible PHI masking, `time.monotonic()`, SME HITL pause |
| **W3** | **Day 18** | A worker crash at Step 4 restarts from Step 1, or a zombie worker corrupts state | Durable `run_steps` Checkpointing + Monotonic Fencing Tokens + `workbench-worker` |
| **W3** | **Day 19** | Users stare at a frozen spinner for 60 seconds with no live progress | Redis Streams event bus → Live SSE Progress UI + independent Analytics Consumer |
| **W3** | **Day 20** | No clinical chain of custody, no role management, no way to rebuild analytics | Users/Roles UI, 4-role RBAC, Immutable Audit Trail, Stream Replay (`0-0`), Feedback |
| **W3** | **Day 21** | Pieces work alone, but leadership needs proof of end-to-end value & AKS plan | Full E2E Clinical Demo + **2-Page Architecture RFC** (unlocking your 4-person squad!) |
