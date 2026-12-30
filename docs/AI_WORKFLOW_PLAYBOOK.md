# AI Workbench — Daily Human + Coding Assistant Playbook

This playbook defines **how you work with your coding assistant** (Antigravity, Claude Code, or Codex) across the 21-day build so you achieve **two goals at once**:
1. Master *AI Engineering* + *DDIA* concepts by designing and breaking real systems.
2. Build **agentic engineering fluency**—knowing what to own manually, what to delegate, how to structure prompts/specs, and how to use project rules, skills, and slash commands effectively.

---

## 1. The Golden Rule: What You Do Manually vs. What You Delegate

Think of yourself as the **Staff Architect & QA Breaker**, and the coding assistant as your **Fast Senior Implementer**.

| Phase | Time | Owner | What You Do | Why |
| :--- | :--- | :--- | :--- | :--- |
| **0. Learn** | Morning | **You (100% Manual)** | Watch the 15–20m YouTube primer + listen to the EPUB chapter & Capstone Drill. | Builds your mental model before touching code. |
| **1. Architect** | 15 min | **You (Manual — No Code Gen)** | Fill out Section 6 (**15-Min Architect Notes**) at the bottom of `docs/plan/day-XX.md` using Template 1 below: data flow, exact schema/API fields, 2–3 failure modes, and the exact failure test you want to prove. *(Optional: use `/grill-me` so the AI quizzes your design instead of designing for you.)* | If the AI designs the architecture, you won't retain DDIA/AI Eng. A crisp 15-line spec also cuts AI hallucinations by ~80%. |
| **2. Plan & Build** | 60 min | **AI Builds, You Steer & Review** | Feed `docs/plan/day-XX.md` (with your 15-min Architect Notes filled in) using **Template 2**. Require a file-by-file plan first (`/plan`), then let the AI write boilerplate, Alembic migrations, endpoints, React UI slices, and `pytest` scaffolding. **You manually review critical logic** (SQL queries, concurrency locks, Docker flags, guardrails). | Maximizes coding speed on boilerplate while keeping you in control of every architectural guarantee. |
| **3. Break & Verify** | 45 min | **You Lead, AI Assists** | Run `pytest`, then **manually break the system**: inspect Postgres tables (`psql`), inspect Redis keys (`redis-cli`), hit `/docs` Swagger UI, kill a worker mid-run, test cross-tenant `curl`, or run the malicious sandbox script. Finish with a 3-bullet learning log. | Proves the concept actually works—and catches the #1 AI coding bug: *tests that mock away the thing they're supposed to prove*. |

### High-Touch Manual Review Days (Never Rubber-Stamp the Diff!)
On these days, **read every line** of the core module the assistant writes:
- **Day 2 (Packer):** Prompt structure & Pydantic retry loop.
- **Day 6 (Hybrid RAG):** SQL `WHERE tenant_id = ... AND is_active = true` pre-filtering + RRF math.
- **Day 12 (Multi-Tenant & Consistency):** Primary vs. replica routing and tenant query scoping.
- **Day 15 (OCC & Idempotency):** Atomic `WHERE version_lock = :expected` and `ON CONFLICT DO NOTHING`.
- **Day 16 (Docker Sandbox):** Every Docker security flag (`--network=none --read-only --pids-limit=64 --user 65534:65534`, zero env passthrough).
- **Day 18 (Checkpointing & Fencing):** Atomic fencing token check (`WHERE fencing_token = :token`).

---

## 2. Five Copy-Paste Templates for Daily Execution

### Template 1: Daily 15-Min Architect Notes (Fill in Section 6 of `docs/plan/day-XX.md`)
Keep everything for the day in **one file** (`docs/plan/day-XX.md`, takes 10–15 min, bullet points only):

```markdown
# Day XX Design Spec — <Topic>

## 1. Concept from Today's Reading
- Key idea I'm applying: <e.g., DDIA Ch. 8 Lost Updates & Compare-and-Set>
- Failure mode I want to prevent: <e.g., Two users editing the same workflow concurrently>

## 2. Contract Decisions (My Choices)
- DB change: <table/column/constraint>
- API change: <method + path + request/response fields + status codes>
- Edge cases to handle:
  1. <edge case 1>
  2. <edge case 2>

## 3. How I Will Prove It Works (Verification Test)
- Normal path: <what should succeed>
- Intentional failure/chaos test: <how I will break it and what exact error/state I expect>
```

---

### Template 2: Kickoff Build Prompt (Start of the 60-Min Build)
Start a **fresh conversation** (or run `/compact`) each day so context stays clean, then paste:

```text
We are building Day XX of the AI Workbench.
Read these files first:
1. AGENTS.md
2. docs/ARCHITECTURE.md
3. docs/plan/day-XX.md (today's full worksheet + my manual 15-Min Architect Notes at the bottom)

Instructions:
- Phase 1 (Plan Only): Propose the exact files you will create/edit, DB migration changes, API schemas, and how the Verification Test will prove the guarantee WITHOUT mocking away the core mechanism. Stop and wait for my approval.
- Phase 2 (After I approve): Implement backend + Alembic migration + pytest tests (`services/workbench-api/tests/test_day_XX.py`) + minimal Vite/React UI slice (`apps/workbench-web/`). Run `make test` and show me the exact command outputs.
```

---

### Template 3: Adversarial Staff-Engineer Review Prompt (End of Build)
After tests pass, run this prompt before moving to manual verification:

```text
Review our `git diff` for Day XX as a skeptical Staff Distributed Systems & AI Security Engineer.
Check specifically for:
1. Did any test mock away the actual architectural guarantee (e.g., mocking Redis/Postgres/Docker instead of testing real behavior)?
2. Are there any missing `tenant_id` filters, race conditions, unbounded loops, or secret leaks?
3. Does the code follow AGENTS.md (all LLM calls via ModelGateway, immutable approved tool versions, clean OpenAPI schemas)?
List only concrete issues with file:line references.
```

---

### Template 4: Chaos / Failure Verification Prompt (During the 45-Min Verify)
When you want to manually poke at the running system:

```text
Give me 3 concrete manual commands I can run right now in my terminal to verify Day XX myself:
1. A `curl` command hitting the happy path.
2. A `curl` or script command triggering the intentional failure/chaos scenario.
3. A `psql` or `redis-cli` inspection command to see the exact persisted state.
```

---

### Template 5: Structured Debugging Prompt (When Something Breaks)
Never paste just `"it's broken, fix it"`. Use:

```text
Bug on Day XX:
- Command run: `<exact command>`
- Expected: <what should happen>
- Actual output / traceback: <paste exact error>
- My hypothesis: <your 1-sentence guess — forces you to think first!>

Diagnose the root cause first before editing code.
```

---

## 3. Using Slash Commands, Project Rules & Custom Skills Effectively

Part of this 21-day course is learning how to **configure your AI environment** like a pro:

### A. Project-Level Rules (`AGENTS.md`)
We have placed [AGENTS.md](../AGENTS.md) in the repo root. Coding assistants automatically read it to follow your architecture guardrails (tenant scoping, `ModelGateway` usage, Docker sandbox flags, no fake mocks) without you repeating them every day.
- **Habit:** Whenever you discover a new convention or fix a recurring AI mistake, add a 1-line rule to `AGENTS.md` (or run `/learn`).

### B. Slash Commands to Use at Each Step
| Slash Command | When to Use It |
| :--- | :--- |
| `/grill-me` | **During the 15-min Architect phase** on tough days (Days 6, 12, 15, 16, 18) — have the AI interview *you* on edge cases before you write a spec. |
| `/plan` | **Start of the 60-min Build** — forces a structured plan and file list before any edits happen. |
| `/browser` | **During the 45-min Verify** on UI days (Days 1, 2, 5, 7, 16, 19, 20, 21) — visually verify file uploads, eval panels, SSE streaming, and RBAC role switching in Chrome. |
| `/learn` | **Whenever you correct the assistant** on a project convention so it remembers it on future days. |
| `/compact` | **Mid-session** if a debugging thread gets long and noisy. |

### C. Custom Project Skills You Can Add Later (Optional Level-Up)
Once you finish Week 1 (around Day 7), you'll notice repetitive workflows. That's the ideal time to create 2 lightweight custom skills (or ask the assistant to create them for you):
1. **`day-kickoff` skill:** Automatically loads `AGENTS.md` + `docs/plan/day-XX.md`, runs the previous day's `pytest` suite to confirm a clean baseline, and enters planning mode.
2. **`day-verify` skill:** Runs `make test` (`services/workbench-api/tests/`), checks `git diff` for missing `tenant_id` filters, exports updated `contracts/openapi.json` via `make openapi`, and checks off completed items in `docs/plan/day-XX.md` and `docs/plan/README.md`.

---

## 4. Four Coding-Assistant Anti-Patterns to Avoid

1. **The "Rubber-Stamp" Trap:** Clicking Accept on 400 lines of code without reading the core 40 lines. *Fix:* Always ask the assistant to explain the 1–2 trickiest functions in plain English and trace the SQL/Redis commands yourself.
2. **The "Mocked-Away Guarantee" Trap:** Assistants love to write unit tests that mock Docker, Redis, or Postgres transactions—so the test passes even when the real system is broken. *Fix:* Explicitly require real Postgres, real Redis, and real Docker containers in your `test_day_XX.py` verification tests (only mock the external LLM API via `LLM_MOCK_MODE=true`).
3. **The "Mega-Prompt" Trap:** Asking the assistant to build 3 days at once. *Fix:* Strictly 1 day per branch/commit (`git commit -m "day-04: latency percentiles & observability"`). Small commits make diffs easy to review and revert.
4. **Skipping the 3-Bullet Reflection:** At the end of each day, fill in the **Day-End 3-Bullet Reflection** at the bottom of `docs/plan/day-XX.md` (*What I built*, *What broke/surprised me*, *1 line for the Day 21 RFC*) and check off the day in `docs/plan/README.md`. On Day 21, your 2-page Architecture RFC will practically write itself!
