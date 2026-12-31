# Day 6 — Coding Assistant Task Specs

> **Trigger one task at a time:**
> ```text
> Use the `workbench-task-runner` skill to execute Task T<N> from `docs/plan/day-06/agent-tasks.md`.
> Read `AGENTS.md` and my Design Decisions in `docs/plan/day-06/guide.md` first.
> Plan first and stop for my approval before editing any files.
> ```

---

## Task T2 — `document_chunks` Schema (`pgvector` + `tsvector`), Indexes & Ingestion Pipeline
- **Owner:** Coding Assistant (Review Gate: You — High-Touch!)
- **Estimated Time:** 40 min
- **Recommended Skills:** `workbench-task-runner`, `/plan`

### 1. Objective
Create the `document_chunks` PostgreSQL table with `pgvector` `HNSW` and `tsvector` `GIN` indexes, and implement deterministic chunking + embedding ingestion in `services/rag.py`.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `services/workbench-api/src/workbench_api/db/models.py` (`DocumentChunk`)
  - `services/workbench-api/alembic/versions/...` (migration enabling `vector` extension + `document_chunks` + `GIN` & `HNSW` indexes)
  - `services/workbench-api/src/workbench_api/llm/client.py` (add `embed_texts(texts)` using OpenAI embeddings in live mode and deterministic unit-normalized 1536-d hash vectors in `LLM_MOCK_MODE=true`)
  - `services/workbench-api/src/workbench_api/services/rag.py` (`chunk_text`, `ingest_document`)
  - `services/workbench-api/tests/test_rag_ingest.py`
- **Out of Scope:** Hybrid search query & routes (`T3`).

### 3. Non-Negotiable Constraints
- `DocumentChunk` inherits `TenantMixin` (`tenant_id NOT NULL`, indexed) and has `document_id (FK uploaded_files.id)`, `department (TEXT DEFAULT 'general')`, `is_active (BOOL DEFAULT true)`, `chunk_index (INT)`, `content (TEXT)`, `embedding (Vector(1536))`, `search_vector (TSVECTOR)`, `metadata_json (JSONB)`.
- Populate `search_vector` via `to_tsvector('english', content)` on insert.
- Chunking splits ~400 words/tokens with 50-word overlap cleanly without dropping trailing text.

### 4. Concrete Contracts
- `await rag.ingest_document(session, tenant_id, document_id, text, department="clinical_ops")` returns number of chunks persisted.

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  make migrate
  cd services/workbench-api && DATABASE_URL=postgresql+asyncpg://workbench:workbench@localhost:5432/workbench_test REDIS_URL=redis://localhost:6379/1 LLM_MOCK_MODE=true .venv/bin/pytest -v tests/test_rag_ingest.py
  ```
- **Pass Criteria:**
  - [ ] `make migrate` creates `document_chunks` with `GIN` and `HNSW` indexes cleanly.
  - [ ] `test_rag_ingest.py` ingests `fixtures/clinical_sop_v1.txt` and asserts rows have non-null 1536-d `embedding` and non-null `search_vector`.

---

## Task T3 — SQL RRF Hybrid Search, Guideline Retirement & Routes
- **Owner:** Coding Assistant (Review Gate: You — High-Touch!)
- **Estimated Time:** 50 min
- **Recommended Skills:** `workbench-task-runner`, `/plan`

### 1. Objective
Implement SQL Reciprocal Rank Fusion (`pgvector` + `tsvector`) with strict metadata pre-filtering, atomic guideline retirement, automatic ingestion on file upload, and `/rag/search` + `/documents/{id}/retire` endpoints.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `services/workbench-api/src/workbench_api/schemas/rag.py` (`RagSearchRequest`, `RagChunkHit`, `RagSearchResponse`)
  - `services/workbench-api/src/workbench_api/services/rag.py` (`hybrid_search`, `retire_document`)
  - `services/workbench-api/src/workbench_api/services/chat.py` (hook `rag.ingest_document` on upload)
  - `services/workbench-api/src/workbench_api/routers/rag.py`
  - `services/workbench-api/src/workbench_api/main.py` (register `rag.router`)
  - `services/workbench-api/tests/test_day_06.py`
- **Out of Scope:** Agent tool wrapper `search_docs` (Day 7).

### 3. Non-Negotiable Constraints
- `WHERE tenant_id = :tenant_id AND is_active = true` (plus optional `AND department = :dept`) MUST be applied **inside both SQL CTEs** before `LIMIT 20`—never post-filtered in Python.
- Fuse top-20 vector hits (`ORDER BY embedding <=> :qvec`) and top-20 BM25 hits (`plainto_tsquery('english', :query)` + `ts_rank_cd`) using RRF: `score = sum(1.0 / (60 + rank))`.
- `retire_document` sets `is_active = false` on both `uploaded_files` and `document_chunks` scoped by `tenant_id` inside one transaction.

### 4. Concrete Contracts (`/api/v1/workbench`)
- `POST /api/v1/workbench/rag/search` — Body: `{"query": "high dosage escalation threshold", "department": "clinical_ops", "top_k": 5}` → `200 RagSearchResponse`
- `PATCH /api/v1/workbench/documents/{doc_id}/retire` → `200 {"document_id": "...", "is_active": false, "chunks_retired": N}` (or `404`)

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  make test
  make openapi
  ```
- **Pass Criteria:**
  - [ ] **Retired Guideline Isolation Test (`test_day_06.py`):** Uploads `clinical_sop_v1.txt`, retires `v1`, uploads `clinical_sop_v2.txt`, queries `"high dosage escalation threshold"`, and asserts **zero** returned chunks belong to `v1` and top hit cites `v2` (`600mg`).
  - [ ] Hybrid search returns hits matching both exact terms (BM25) and semantic queries (vector).
