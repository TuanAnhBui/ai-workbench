# Day 1 — Service Skeleton, Pluggable Identity & Workbench Chat API

- **Time Budget:** 3 hours (Heavy Setup Day: 20m Architect / 90m Build / 60m Break & Verify)
- **Prerequisite:** [Day 0: Repo Structure & Environment Setup](../REPO_AND_ENV_SETUP.md) completed (`make up` healthy, `.venv` installed).
- **Morning Study Bridge:**
  - **YouTube (15m):** Andrej Karpathy — *Intro to Large Language Models*
  - **EPUB:** *AI Engineering Ch. 1: Introduction to Building AI Applications* (Three layers of the AI stack; why AI apps differ from traditional CRUD).
- **Goal:** Stand up the FastAPI service (`workbench_api`) with platform-ready health probes, pluggable identity, multi-turn chat + file upload APIs, and the initial Vite + React reference chat page.

---

## 1. Best Practices & "Why" Notes
- **Pluggable Identity (`auth/provider.py`):** Never read `request.headers["X-Tenant-Id"]` inside routers. Extract `IdentityContext(tenant_id, user_id, role)` in one provider so swapping header auth for corporate SSO/JWT later touches **one file**.
- **`BlobStore` Seam (`services/blob_store.py`):** Save raw uploaded bytes behind a tiny `BlobStore` protocol (`LocalBlobStore` under `data/uploads/` now → `AzureBlobStore` on AKS later).
- **Schema vs. ORM Separation:** Keep Pydantic request/response models in `schemas/chat.py` separate from SQLAlchemy tables in `db/models.py` so DB refactors never leak into `contracts/openapi.json`.
- **Root `.env` Resolution (`config.py`):** Because `Makefile` runs `uvicorn`, `alembic`, and `pytest` from `services/workbench-api/`, resolve `env_file=(Path(__file__).resolve().parents[4] / ".env", ".env")` in `Settings` so root `.env` loads reliably from any working directory *and* inside Docker.
- **Isolated Test DB + Session Event Loop (`tests/conftest.py`):** Point `make test` at `workbench_test` + Redis DB `1` so automated tests never pollute/wipe your local dev DB. Use `httpx.AsyncClient(transport=ASGITransport(app=app), base_url="http://test")` with session-scoped `pytest-asyncio` loop (or `NullPool`) to avoid `asyncpg` cross-loop `RuntimeError`s.
- **Day 1 Test Hygiene:** Always pass explicit `X-Tenant-Id: tenant_demo` in tests starting today so strict tenant enforcement on Day 12 never breaks Day 1 tests.

---

## 2. Exact Files to Create / Modify
- `fixtures/clinical_sop_v1.txt` — Synthetic clinical annotation & extraction SOP (100% fake data, zero real PHI: required fields `diagnosis_code`, `medication`, `dosage_mg`, `adverse_event_flag`, `evidence_quote`, severity escalation threshold).
- `fixtures/clinical_notes_batch1.csv` — 15–20 synthetic de-identified clinical notes with 3 deliberate annotation edge cases (missing dosage, unit conversion needed `mcg`→`mg`, severe adverse event).
- `services/workbench-api/src/workbench_api/config.py` — Pydantic `BaseSettings` reading `.env`.
- `services/workbench-api/src/workbench_api/auth/provider.py` — `IdentityContext(tenant_id, user_id, role)` (`role` ∈ `user | sme | developer | admin`, defaulting to `user` in local dev) + `get_identity()`.
- `services/workbench-api/src/workbench_api/db/base.py` — `DeclarativeBase`, `TenantMixin` (`tenant_id: Mapped[str]`, indexed, `nullable=False`), `TimestampMixin`.
- `services/workbench-api/src/workbench_api/db/session.py` — Async SQLAlchemy engine + `get_db_session()`.
- `services/workbench-api/src/workbench_api/db/models.py` — `ChatSession`, `ChatMessage`, `UploadedFile`.
- `services/workbench-api/alembic/` — Initialized via `alembic init -t async alembic` + first migration.
- `services/workbench-api/src/workbench_api/llm/client.py` — Thin async `openai` SDK wrapper with `LLM_MOCK_MODE=true` deterministic responses.
- `services/workbench-api/src/workbench_api/services/blob_store.py` — `BlobStore` protocol + `LocalBlobStore`.
- `services/workbench-api/src/workbench_api/schemas/chat.py` — Pydantic API models.
- `services/workbench-api/src/workbench_api/services/chat.py` — File text extraction (`.txt`, `.csv`, `.pdf` via `pypdf`) + chat turn orchestration.
- `services/workbench-api/src/workbench_api/routers/chat.py` — Thin HTTP routes.
- `services/workbench-api/src/workbench_api/main.py` — FastAPI app factory, CORS, `X-Request-Id` middleware, `/healthz`, `/readyz`.
- `apps/workbench-web/` — Scaffold Vite + React + TS + Tailwind; create `src/api/client.ts` and `src/pages/WorkbenchChat.tsx`.
- `services/workbench-api/tests/conftest.py` — Session-scoped async engine/migration setup against `workbench_test`, per-test cleanup, and `httpx.AsyncClient(transport=ASGITransport(app=app))` fixture.
- `services/workbench-api/tests/test_day_01.py`.

---

## 3. Concrete Data & API Contracts

### Database Tables
- `chat_sessions`: `id (UUID PK)`, `tenant_id (TEXT NOT NULL IDX)`, `user_id (TEXT NOT NULL)`, `title (TEXT)`, `created_at (TIMESTAMPTZ)`
- `chat_messages`: `id (UUID PK)`, `tenant_id (TEXT NOT NULL IDX)`, `session_id (UUID FK)`, `role (TEXT: user|assistant|system)`, `content (TEXT)`, `created_at (TIMESTAMPTZ)`
- `uploaded_files`: `id (UUID PK)`, `tenant_id (TEXT NOT NULL IDX)`, `session_id (UUID FK)`, `filename (TEXT)`, `content_type (TEXT)`, `blob_uri (TEXT)`, `text_content (TEXT)`, `metadata_json (JSONB)`, `is_active (BOOL DEFAULT true)`, `created_at (TIMESTAMPTZ)`

### Endpoints (`/api/v1/workbench`)
| Method & Path | Request | Response (`200`/`201`) |
| :--- | :--- | :--- |
| `GET /healthz` | — | `{"status": "ok"}` |
| `GET /readyz` | — | `{"status": "ready", "postgres": "ok", "redis": "ok"}` (or `503`) |
| `POST /api/v1/workbench/sessions` | `{"title": "Clinical Annotation Batch 1"}` | `{"id": "...", "tenant_id": "tenant_demo", "title": "...", "created_at": "..."}` |
| `POST /api/v1/workbench/sessions/{id}/uploads` | `multipart/form-data` (`file`) | `{"id": "...", "filename": "clinical_notes_batch1.csv", "metadata": {"rows": 18, "chars": 2140}}` |
| `POST /api/v1/workbench/sessions/{id}/chat` | `{"message": "Summarize extraction rules"}` | `{"user_message": {...}, "assistant_message": {...}, "attached_files": [...]}` |
| `GET /api/v1/workbench/sessions/{id}` | — | `{"id": "...", "messages": [...], "files": [...]}` |

---

## 4. Step-by-Step Build Checklist
- [ ] Create `fixtures/clinical_sop_v1.txt` and `fixtures/clinical_notes_batch1.csv` (100% synthetic).
- [ ] Implement `config.py`, `auth/provider.py`, `db/{base,session,models}.py`, `llm/client.py`, `services/blob_store.py`.
- [ ] Run `cd services/workbench-api && .venv/bin/alembic init -t async alembic`, configure `env.py` with `Base.metadata`, create initial migration, and run `make migrate`.
- [ ] Implement `schemas/chat.py`, `services/chat.py`, `routers/chat.py`, and `main.py` (`/healthz`, `/readyz`).
- [ ] Scaffold `apps/workbench-web/` (Vite + React + TS + Tailwind) and wire `WorkbenchChat.tsx`.
- [ ] Export OpenAPI schema (`make openapi` → `contracts/openapi.json`).
- [ ] Write and run `services/workbench-api/tests/test_day_01.py` (`make test`).

---

## 5. Success Criteria & Verification Tests
- [ ] `GET /healthz` returns `200`; `GET /readyz` verifies live Postgres + Redis.
- [ ] Uploading `.txt`, `.csv`, and `.pdf` extracts text, stores raw bytes via `LocalBlobStore`, and attaches metadata to the session.
- [ ] **Verification Test (`test_day_01.py`):** Upload `clinical_sop_v1.txt` + `clinical_notes_batch1.csv`, run a 5-turn chat, reload `GET /sessions/{id}`, and assert 10 persisted messages + both files attached + assistant response references file context.
- [ ] **Manual Checks:**
  ```bash
  curl -s http://localhost:8000/readyz
  docker exec -it workbench-postgres psql -U workbench -d workbench -c "\dt"
  ```
- [ ] React UI at `http://localhost:5173` completes one upload + chat flow cleanly.

---

## 6. My 15-Min Architect Notes & Day-End Learning Log
### Architect Notes (Fill Before Coding)
- Edge cases I want to watch:

### Day-End 3-Bullet Reflection (Fill After Verify)
- **What I built:**
- **What surprised me / broke:**
- **1 line for Day 21 RFC:**
