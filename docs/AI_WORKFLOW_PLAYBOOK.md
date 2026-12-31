# AI Workbench — Daily Human + Coding Assistant Playbook (Spec-Driven Engineering)

This playbook defines **how you work with your coding assistant** (Antigravity, Claude Code, or Codex) across the 21-day build so you achieve **two goals at once**:
1. Master *AI Engineering* + *DDIA* concepts by designing, reviewing, and breaking real systems.
2. Master **Spec-Driven Agentic Engineering**—breaking days into small vertical tasks, separating human design from agent execution specs, using skills effectively, and auditing diffs like a Staff Engineer.

---

## 1. The Spec-Driven Two-File Architecture (Per Day)

Never throw an entire day into one mega-prompt. Each day is split into **two purpose-built files**:

```text
docs/plan/day-XX/
├── guide.md          # FOR YOU: Day Objective, Course Bridge, Task Map (T1..T5),
│                     #          YOUR Manual Tasks (T1, Diff Gates, T5), Skills, Reflection
└── agent-tasks.md    # FOR CODING ASSISTANT: Machine-crisp, self-contained Task Specs
                      #          (T2, T3, T4) executed ONE task at a time!
```

**Why this is industry best practice:**
- **Zero Mega-Prompts:** Each task takes 15–35 minutes, builds 1 tight vertical slice, and has its own verification test before you move on.
- **Version-Controlled & Team-Ready:** Prompts in chat vanish; specs in Git are reviewable, diffable, and reusable by your 4-person squad in Month 2.
- **Clean Context Window:** You point the agent at **one Task ID** (`T2`, then `T3`, then `T4`)—never polluting context with future tasks.

---

## 2. Skills Matrix: Manual Skills vs. Coding Assistant Skills

### A. Skills for **YOUR Manual Tasks** (`T1` Design, Diff Review Gates, `T5` Break & Audit)
| Manual Activity | Core Engineering Skill You Practice | Exact Skill / Command to Pair With |
| :--- | :--- | :--- |
| **T1 — Design & Edge Cases (No Code Gen)** | Data modeling, API contract design, failure-mode enumeration (DDIA) | **`grill-me`** *(Matt Pocock)* — have the AI interrogate *your* design decisions before you lock them |
| **Diff Review Gate (after each Agent task)** | Auditing SQL queries, `tenant_id` scoping, concurrency/locking, Docker flags | Manually read the 2–3 critical files listed in `guide.md` |
| **T5 — Break, Verify & Audit** | Adversarial QA, chaos testing, `psql` / `redis-cli` / Swagger inspection | **`workbench-adversarial-review`** *(copy from `templates/skills/`)* |
| **End of Week 1 (Day 7) & Week 2 (Day 14)** | Reviewing module boundaries & avoiding tech debt | **`improve-codebase-architecture`** *(Matt Pocock)* |

### B. Skills for **CODING ASSISTANT Tasks** (`T2`, `T3`, `T4`)
| Agent Activity | External / Built-In Skill or Command | Template Skill (`templates/skills/`) |
| :--- | :--- | :--- |
| **Executing Any Vertical Task (`T2`, `T3`, `T4`)** | `/plan` — forces Plan-First approval before editing | **`workbench-task-runner`** (`templates/skills/workbench-task-runner/SKILL.md`) |
| **Pure-Logic / Validation / State-Machine Tasks** *(Days 2, 3, 5, 6, 7, 10, 11, 15, 17)* | **`tdd`** *(Matt Pocock)* — strict red→green vertical slices | Paired with `workbench-task-runner` |
| **Frontend Tasks (`apps/workbench-web/`)** | **`modern-web-guidance`** + `/browser` + **`chrome-devtools`** | Paired with `workbench-task-runner` |
| **Auditing the Day's Diff** | — | **`workbench-adversarial-review`** (`templates/skills/workbench-adversarial-review/SKILL.md`) |
| **Context & Learning Hygiene** | `/compact` (between heavy tasks like backend `T3` → frontend `T4`), `/learn` (persist recurring fixes) | Update `AGENTS.md` with any new team-wide rule |

---

## 3. The 5-Block Agent Task Spec Standard (How `agent-tasks.md` Is Structured)

When authoring future tasks (for yourself in Weeks 2–3 or for your 4-person squad in Month 2), structure every task spec with these exact 5 blocks:

```markdown
## Task T<N> — <Short Imperative Title>
- **Owner:** Coding Assistant (Review Gate: You)
- **Estimated Time:** 20–35 min
- **Recommended Skills:** `workbench-task-runner` (+ `modern-web-guidance` if UI)

### 1. Objective
<1–2 plain-language sentences (minimal jargon) explaining what capability we will have once this task is done—save technical file/library details for Sections 2–4.>

### 2. Exact Scope & Files
- Create/Modify: `<exact file paths>`
- Out of Scope (Do NOT Touch): `<explicit anti-goals / future tasks>`

### 3. Non-Negotiable Constraints
- <Rule 1: e.g., tenant_id scoping, single LLM entrypoint, atomic SQL>
- <Rule 2: e.g., zero raw ORM returned from routers>

### 4. Concrete Contracts (DB / API / JSON)
<Exact columns, status codes, or JSON payload shapes.>

### 5. Verification Command & Binary Pass Criteria
- Command: `<exact pytest / curl / npm build command>`
- Criteria:
  - [ ] <Measurable pass condition 1>
  - [ ] <Measurable pass condition 2>
```

---

## 4. Four Copy-Paste Chat Prompts (Ultra-Clean Triggers)

### Prompt 1: Execute One Agent Task (Use for `T2`, `T3`, `T4`)
Start a fresh chat (or run `/compact` between tasks) and paste:

```text
Use the `workbench-task-runner` skill to execute Task T<N> from `docs/plan/day-XX/agent-tasks.md`.
Read `AGENTS.md` and my Design Decisions in `docs/plan/day-XX/guide.md` first.

Rules:
1. PLAN FIRST: List exact files to create/edit, key design choices, and the exact verification command(s). Stop and wait for my approval.
2. STRICT SCOPE: Implement ONLY Task T<N>. Do not jump ahead to other tasks.
3. REAL VERIFICATION: Run the verification command(s) against real local services and paste exact output.
```

### Prompt 2: Adversarial Diff Audit (Use During `T5 — Break & Verify`)
```text
Use the `workbench-adversarial-review` skill to audit our `git diff` for Day XX.
List only concrete blockers or warnings with `file:line` references, and explicitly verify no test mocked away Postgres, Redis, or Docker.
```

### Prompt 3: Manual Chaos / Terminal Check Helper
```text
Give me 3 concrete manual commands I can run right now in Ubuntu WSL2 to verify Day XX myself:
1. A `curl` command hitting the happy path.
2. A `curl` or script command triggering today's intentional failure/chaos case.
3. A `psql` or `redis-cli` command to inspect the persisted state directly.
```

### Prompt 4: Structured Debugging (When Something Fails)
Never paste just `"it's broken, fix it"`. Use:
```text
Bug on Day XX / Task T<N>:
- Command run: `<exact command>`
- Expected: <what should happen>
- Actual output / traceback: <paste exact error>
- My hypothesis: <your 1-sentence guess — forces you to think first!>

Diagnose the root cause first before editing any code.
```

---

## 5. High-Touch Manual Diff Review Days (Read Every Line!)
Never rubber-stamp diffs on these days:
- **Day 2 (Packer):** Prompt structure, tool-gap extraction & Pydantic retry loop.
- **Day 5 (SME-First Gate):** Role enforcement + `DRAFT` → `APPROVED` vs. `PENDING_DEV_REVIEW` branching.
- **Day 6 (Hybrid RAG):** SQL `WHERE tenant_id = ... AND is_active = true` pre-filtering inside both CTEs + RRF math.
- **Day 12 (Multi-Tenant & Consistency):** Primary vs. replica routing and tenant query scoping.
- **Day 15 (OCC & Idempotency):** Atomic `WHERE version_lock = :expected` and `ON CONFLICT DO NOTHING`.
- **Day 16 (Docker Sandbox):** Every Docker security flag (`--network=none --read-only --pids-limit=64 --user 65534:65534`, empty env, kill on timeout).
- **Day 18 (Checkpointing & Fencing):** Atomic fencing token check (`WHERE fencing_token = :token`).
