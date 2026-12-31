# Day 1 — Coding Assistant Task Specs

> **How to trigger each task (run ONE at a time — never combine T2+T3+T4):**
> ```text
> Use the `workbench-task-runner` skill to execute Task T<N> from `docs/plan/day-01/agent-tasks.md`.
> Read `AGENTS.md` and my Design Decisions in `docs/plan/day-01/guide.md` first.
> Plan first and stop for my approval before editing any files.
> ```

---

## Task T2 — Core Service Spine, Async Alembic & Health Probes
- **Owner:** Coding Assistant (Review Gate: You)
- **Estimated Time:** 30 min
- **Recommended Skills:** `workbench-task-runner`, `/plan`

### 1. Objective
Have a running backend service that knows who is calling it, stores data in your local database, reports whether Postgres and Redis are healthy, and lets automated tests run safely in isolation without touching your local dev data.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `services/workbench-api/src/workbench_api/config.py`
  - `services/workbench-api/src/workbench_api/auth/provider.py`
  - `services/workbench-api/src/workbench_api/db/base.py`
  - `services/workbench-api/src/workbench_api/db/session.py`
  - `services/workbench-api/src/workbench_api/db/models.py` (`ChatSession`, `ChatMessage`, `UploadedFile`)
  - `services/workbench-api/alembic/` & `alembic.ini` (via `alembic init -t async alembic` + initial migration)
  - `services/workbench-api/src/workbench_api/main.py` (FastAPI app factory, CORS for `http://localhost:5173`, `X-Request-Id` middleware, `/healthz`, `/readyz`)
  - `services/workbench-api/tests/conftest.py`
  - `services/workbench-api/tests/test_health.py`
- **Out of Scope (Do NOT Touch):** Chat/upload routers, `llm/client.py`, `BlobStore`, or `apps/workbench-web/` (those are `T3` and `T4`).

### 3. Non-Negotiable Constraints
- `config.py` MUST resolve root `.env`: `env_file=(Path(__file__).resolve().parents[4] / ".env", ".env")`.
- `auth/provider.py` defines `IdentityContext(tenant_id, user_id, role)` where `role: Literal["user", "sme", "developer", "admin"] = "user"` and reads `X-Tenant-Id` (default `"tenant_demo"` in local dev), `X-User-Id`, `X-User-Role`.
- Every ORM table inherits `TenantMixin` (`tenant_id: Mapped[str] = mapped_column(String, nullable=False, index=True)`).
- `tests/conftest.py` uses `httpx.AsyncClient(transport=ASGITransport(app=app), base_url="http://test")` against real `workbench_test` Postgres + Redis DB `1` (use `NullPool` or session-scoped engine to avoid `asyncpg` cross-loop errors).

### 4. Concrete Contracts
- Tables:
  - `chat_sessions(id UUID PK, tenant_id TEXT NOT NULL IDX, user_id TEXT NOT NULL, title TEXT, created_at TIMESTAMPTZ)`
  - `chat_messages(id UUID PK, tenant_id TEXT NOT NULL IDX, session_id UUID FK, role TEXT, content TEXT, created_at TIMESTAMPTZ)`
  - `uploaded_files(id UUID PK, tenant_id TEXT NOT NULL IDX, session_id UUID FK, filename TEXT, content_type TEXT, blob_uri TEXT, text_content TEXT, metadata_json JSONB, is_active BOOL DEFAULT true, created_at TIMESTAMPTZ)`
- Endpoints:
  - `GET /healthz` → `200 {"status": "ok"}`
  - `GET /readyz` → `200 {"status": "ready", "postgres": "ok", "redis": "ok"}` (or `503` if either is unreachable)

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  make migrate
  cd services/workbench-api && DATABASE_URL=postgresql+asyncpg://workbench:workbench@localhost:5432/workbench_test REDIS_URL=redis://localhost:6379/1 LLM_MOCK_MODE=true .venv/bin/pytest -v tests/test_health.py
  ```
- **Pass Criteria:**
  - [ ] `make migrate` applies initial Alembic migration cleanly to `workbench`.
  - [ ] `tests/test_health.py` passes against real `workbench_test` Postgres + Redis DB `1`.
  - [ ] Every response includes an `X-Request-Id` header.

---

## Task T3 — Chat & File Upload Vertical Slice
- **Owner:** Coding Assistant (Review Gate: You)
- **Estimated Time:** 45 min
- **Recommended Skills:** `workbench-task-runner`, `/plan` *(run `/compact` after T3 finishes)*

### 1. Objective
Allow a user to start a chat session, upload clinical documents (`.txt`, `.csv`, or `.pdf`), chat back and forth with an AI that understands those uploaded files, and reload the saved conversation history.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `services/workbench-api/src/workbench_api/llm/client.py`
  - `services/workbench-api/src/workbench_api/services/blob_store.py` (`BlobStore` protocol + `LocalBlobStore` writing under `data/uploads/`)
  - `services/workbench-api/src/workbench_api/schemas/chat.py`
  - `services/workbench-api/src/workbench_api/services/chat.py`
  - `services/workbench-api/src/workbench_api/routers/chat.py` (mounted at `/api/v1/workbench`)
  - `services/workbench-api/src/workbench_api/main.py` (register `chat.router`)
  - `services/workbench-api/tests/test_day_01.py`
- **Out of Scope (Do NOT Touch):** Workflow packing (Day 2), RAG chunking (Day 6), or `apps/workbench-web/` (`T4`).

### 3. Non-Negotiable Constraints
- Keep `routers/chat.py` strictly thin (auth via `Depends(get_identity)`, call `ChatService`, return Pydantic models from `schemas/chat.py`).
- All SQL queries filter strictly by `identity.tenant_id`.
- `llm/client.py` uses `openai.AsyncOpenAI` in live mode and returns deterministic, context-aware responses (referencing attached filenames/snippets) when `LLM_MOCK_MODE=true`.
- Reject unsupported file extensions (only `.txt`, `.csv`, `.pdf`) or empty files with HTTP `400`; reject nonexistent `session_id` with HTTP `404`.
- All test requests pass explicit `X-Tenant-Id: tenant_demo`.

### 4. Concrete Contracts (`/api/v1/workbench`)
- `POST /api/v1/workbench/sessions` — Body: `{"title": "Clinical Batch 1"}` → `201 SessionResponse`
- `POST /api/v1/workbench/sessions/{session_id}/uploads` — `multipart/form-data` (`file`) → `201 UploadResponse` (metadata includes `filename`, `content_type`, `chars`, and `rows` for CSV / `pages` for PDF)
- `POST /api/v1/workbench/sessions/{session_id}/chat` — Body: `{"message": "..."}` → `200 ChatTurnResponse` (`user_message`, `assistant_message`, `attached_files`)
- `GET /api/v1/workbench/sessions/{session_id}` → `200 SessionDetailResponse` (`messages` ordered chronologically, `files`)

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  make test
  make openapi
  ```
- **Pass Criteria:**
  - [ ] `test_day_01.py` uploads `fixtures/clinical_sop_v1.txt` + `fixtures/clinical_notes_batch1.csv`, executes a 5-turn chat, reloads `GET /sessions/{id}`, and asserts 10 persisted messages + both files attached + assistant response references uploaded context.
  - [ ] `test_day_01.py` proves unsupported `.exe` upload returns `400` and unknown `session_id` returns `404`.
  - [ ] `make openapi` generates non-empty valid JSON at `contracts/openapi.json`.

---

## Task T4 — Thin Reference Frontend (`WorkbenchChat.tsx`)
- **Owner:** Coding Assistant (Verify Gate: You + `/browser`)
- **Estimated Time:** 35 min
- **Recommended Skills:** `workbench-task-runner`, `modern-web-guidance`, `/browser`

### 1. Objective
Give users a working browser screen where they can start a session, upload clinical files, chat with the workbench, and clearly see which files are attached to the conversation.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `apps/workbench-web/` (Vite React-TS scaffold + Tailwind)
  - `apps/workbench-web/src/api/client.ts` (typed `fetch` wrapper injecting `X-Tenant-Id`, `X-User-Id`, `X-User-Role`)
  - `apps/workbench-web/src/pages/WorkbenchChat.tsx` (new session, `.txt`/`.csv`/`.pdf` upload, multi-turn chat, attached file metadata sidebar)
  - `apps/workbench-web/src/App.tsx`
- **Out of Scope (Do NOT Touch):** Backend Python files, complex styling/branding (frontend team rebuilds branded UI later), or Day 2 Pack button.

### 3. Non-Negotiable Constraints
- Read and follow `modern-web-guidance` for clean semantic HTML, accessible form inputs, and error states.
- Communicate strictly over HTTP to `VITE_API_BASE_URL` (default `http://localhost:8000/api/v1/workbench`).
- Display clear inline error banners on HTTP `400`/`404`/`500` responses.

### 4. Concrete Contracts
- Uses `POST /sessions`, `POST /sessions/{id}/uploads`, `POST /sessions/{id}/chat`, and `GET /sessions/{id}` matching `contracts/openapi.json`.

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  cd apps/workbench-web && npm run build
  ```
- **Pass Criteria:**
  - [ ] `npm run build` succeeds with zero TypeScript or Vite errors.
  - [ ] Verified live in browser (`http://localhost:5173` against `make dev-api`): creating a session, uploading a `.txt`/`.csv`, and sending a chat message work with zero console/CORS errors.
