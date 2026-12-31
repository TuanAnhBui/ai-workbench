# Day 1 Guide — Service Skeleton, Pluggable Identity & Chat/Upload API

## Day Objective
By the end of Day 1, we will have a working local AI Workbench where a clinical specialist can open a browser, upload clinical SOP/note files, have a multi-turn conversation with an AI that can read those files, and reload the full conversation history anytime.

- **Time Budget:** 3 hours (Heavy Setup Day)
- **Prerequisite:** [Day 0: Repo Structure & Environment Setup](../../REPO_AND_ENV_SETUP.md) green (`docker ps` healthy, `workbench_test` created, `uv` `.venv` installed).
- **Morning Study Bridge:**
  - **YouTube (15m):** Andrej Karpathy — *Intro to Large Language Models*
  - **EPUB:** *AI Engineering Ch. 1: Introduction to Building AI Applications* (Three layers of the AI stack; why AI apps need iterative evaluation and clear boundaries vs. traditional CRUD).
- **Agent Spec File:** [agent-tasks.md](agent-tasks.md)

---

## Task Execution Map (Build Strictly in Order: `T1` → `T5`)

| Task | Owner | Time | What We Build / Do | Recommended Skills / Commands | Gate Before Next Task |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **T1** | **YOU (Manual)** | 20m | Verify infra, author 2 synthetic clinical fixtures, lock edge-case design | Manual architecture + `/grill-me` (optional) | 2 fixtures exist (0 real PHI); Design Decisions filled below |
| **T2** | **AGENT** → **YOU Review** | 30m | Core Service Spine (`config`, `auth/provider`, `db`, async Alembic, `/healthz`, `/readyz`, `conftest.py`) | `workbench-task-runner`, `/plan` | `make migrate` + `pytest tests/test_health.py` green |
| **T3** | **AGENT** → **YOU Review** | 45m | Chat + File Upload Vertical Slice (`llm/client`, `BlobStore`, `schemas`, `services/chat`, `routers/chat`, `test_day_01.py`) | `workbench-task-runner`, `/plan`, `/compact` after | `make test` + `make openapi` green |
| **T4** | **AGENT** → **YOU Verify** | 35m | Thin Reference UI (`apps/workbench-web/` Vite+React+TS+Tailwind, `WorkbenchChat.tsx`) | `workbench-task-runner`, `modern-web-guidance`, `/browser` | `npm run build` green + live chat/upload in Chrome |
| **T5** | **YOU (Manual)** | 30m | Break, Audit (`workbench-adversarial-review`), inspect Postgres, reflect & commit | `workbench-adversarial-review`, `psql`, `curl` | 0 blockers; `day-01` pushed to `main` |

---

## Best-Practice & "Why" Notes (What You're Learning Today)
1. **Pluggable Identity (`auth/provider.py`):** Extract `IdentityContext(tenant_id, user_id, role)` in one dependency (`user | sme | developer | admin`). Swapping header auth for Entra ID / OIDC JWT in Month 2 touches **one file**.
2. **`BlobStore` Seam (`services/blob_store.py`):** Persist raw uploaded bytes via `LocalBlobStore` (`data/uploads/`) behind a clean interface → swaps to `AzureBlobStore` on AKS later.
3. **Root `.env` Resolution (`config.py`):** Resolve `env_file=(Path(__file__).resolve().parents[4] / ".env", ".env")` so `uvicorn`, `alembic`, and `pytest` find root `.env` regardless of working directory.
4. **Isolated Test DB (`workbench_test` + Redis DB `1`):** Keeps automated `pytest` runs cleanly isolated from your local dev DB (`workbench`), using session-scoped `pytest-asyncio` loops to prevent `asyncpg` cross-loop errors.

---

## YOUR Manual Tasks & Review Gates

### Task T1 — Pre-Check, Synthetic Fixtures & Design Decisions `[YOU — Manual · 20m]`
- **Skills Practiced:** Domain modeling, API edge-case design, clinical privacy hygiene (100% synthetic data). *(Optional: run `/grill-me` after writing your bullets to test your thinking.)*
- **Steps:**
  1. [ ] Verify WSL2 infra is healthy: `docker ps` (`workbench-postgres`, `workbench-redis`, `workbench-searxng` all `Up`).
  2. [ ] Create **`fixtures/clinical_sop_v1.txt`** (100% synthetic, zero real PHI): define a realistic clinical annotation guideline requiring `diagnosis_code`, `medication`, `dosage_mg`, `adverse_event_flag`, `evidence_quote`, plus dosage escalation threshold (`> 500mg/day`) and severe adverse-event SME escalation rule.
  3. [ ] Create **`fixtures/clinical_notes_batch1.csv`** (15–20 synthetic de-identified rows with columns `note_id,patient_alias,note_text`, including 3 deliberate edge cases: missing dosage, unit needing `mcg`→`mg` conversion, and a severe adverse event).
  4. [ ] Fill in **My Design Decisions** at the bottom of this file (allowed file extensions, max file size, exact status codes for invalid upload / unknown session).
- **T1 Pass Criteria:**
  - [ ] `fixtures/clinical_sop_v1.txt` and `fixtures/clinical_notes_batch1.csv` exist with zero real patient PHI.
  - [ ] Your Design Decisions section below is filled in before triggering `T2`.

### Your Diff Review Gates & How to Communicate With the Coding Assistant

Follow this exact communication script for each task so you build disciplined agentic habits:

1. **During T1 (Manual Design — Optional Stress-Test):**
   - **Skill:** `grill-me` *(Matt Pocock)*
   - **What to say:** *"Use `grill-me` to interview me on my Day 1 Design Decisions in `docs/plan/day-01/guide.md` (file upload edge cases, `BlobStore` seam, `IdentityContext` defaults). Ask one sharp question at a time; do NOT write code."*
2. **Triggering T2 (`Core Service Spine`):**
   - **Skills:** `workbench-task-runner` + `/plan`
   - **What to say:** *"Use `workbench-task-runner` to execute Task T2 from `docs/plan/day-01/agent-tasks.md`. Read `AGENTS.md` and my Design Decisions in `docs/plan/day-01/guide.md` first. Plan first and stop for my approval."*
   - **Before typing `"Approved"`:** Check that the plan resolves root `.env` in `config.py`, puts `TenantMixin` (`tenant_id NOT NULL`) on all 3 models, and points `conftest.py` at real `workbench_test` Postgres + Redis DB `1`.
   - **Your Manual Diff Review after T2:** Read `auth/provider.py`, `config.py`, and `db/models.py` line-by-line.
3. **Triggering T3 (`Chat + Upload Slice`):**
   - **Skills:** `workbench-task-runner` + `/plan` *(run `/compact` once T3 passes!)*
   - **What to say:** *"Use `workbench-task-runner` to execute Task T3 from `docs/plan/day-01/agent-tasks.md`. Keep `routers/chat.py` strictly thin and route LLM calls through `llm/client.py`. Plan first and stop for my approval."*
   - **Your Manual Diff Review after T3:** Read `routers/chat.py`, `services/chat.py`, and `tests/test_day_01.py`. Push back if any SQL query or direct `request.headers` read sits inside `routers/chat.py`.
4. **Triggering T4 (`Thin Reference UI`):**
   - **Skills:** `workbench-task-runner` + `modern-web-guidance` + `/browser`
   - **What to say:** *"Run `/compact` first, then use `workbench-task-runner` and `modern-web-guidance` to execute Task T4 from `docs/plan/day-01/agent-tasks.md`. Keep styling minimal and clean; verify live upload + chat in the browser via `/browser`."*
5. **During T5 (Adversarial Audit):**
   - **Skill:** `workbench-adversarial-review`
   - **What to say:** *"Use `workbench-adversarial-review` to audit our Day 1 `git diff`. Flag any mocked-away Postgres/Redis checks, missing `tenant_id` filters, or raw ORM responses with `file:line`."*

### Task T5 — Break, Audit, Verify & Commit `[YOU — Manual · 30m]`
- **Skills Used:** Adversarial diff auditing (`workbench-adversarial-review`), manual QA (`curl`, `psql`, Swagger `/docs`).
- **Steps:**
  1. [ ] Run `make test` yourself and confirm 100% green.
  2. [ ] Run Prompt 2 (`workbench-adversarial-review`) on `git diff` and resolve any `[BLOCKER]` items.
  3. [ ] Start both servers (`make dev-api` & `make dev-web`) and run manual verification:
     ```bash
     curl -s http://localhost:8000/healthz
     curl -s http://localhost:8000/readyz
     docker exec -it workbench-postgres psql -U workbench -d workbench -c "\dt"
     ```
  4. [ ] **Intentional Failure Checks:**
     - Upload an unsupported `.exe` or empty file → verify HTTP `400` (not `500`).
     - Send a chat turn to a random UUID `session_id` → verify HTTP `404`.
  5. [ ] Open `http://localhost:5173`, upload `clinical_sop_v1.txt` + `clinical_notes_batch1.csv`, run 2–3 chat turns, and confirm attached file metadata renders.
  6. [ ] Fill in your **Day-End 3-Bullet Reflection** below, check off Day 1 in `docs/plan/README.md`, and commit:
     ```bash
     git add -A && git commit -m "day-01: workbench-api skeleton, pluggable identity, chat+upload API & reference UI" && git push origin main
     ```

---

## My Design Decisions (Fill During T1) & Day-End Reflection

### My Design Decisions (T1 — Before Calling Coding Assistant)
- Allowed upload extensions & max size:
- Edge cases & status codes I want enforced:
- Notes for the Coding Assistant:

### Day-End 3-Bullet Reflection (T5 — Feeds Day 21 RFC)
- **What I built:**
- **What surprised me / broke:**
- **1 line for Day 21 RFC:**
