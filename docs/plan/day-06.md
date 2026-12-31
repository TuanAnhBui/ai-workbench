# Day 6 — Multi-Model Postgres Schema & Hybrid RAG

- **Time Budget:** 3 hours (Heavy SQL/Index Day: 20m Architect / 90m Build / 60m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** ByteByteGo — *SQL vs NoSQL / Graph Databases Explained*
  - **EPUB:** *DDIA Ch. 3: Data Models and Query Languages* (Relational vs. document vs. graph; matching storage structures & indexes to access patterns).
- **Goal:** Build a real Hybrid RAG layer inside PostgreSQL combining `pgvector` cosine similarity (HNSW) + `tsvector` BM25 full-text search (GIN) fused with Reciprocal Rank Fusion (RRF) and strict SQL metadata pre-filtering (`tenant_id`, `department`, `is_active=true`).

---

## 1. Best Practices & "Why" Notes
- **Always Pre-Filter in SQL, Never Post-Filter in Python:** Filter `WHERE tenant_id = :t AND is_active = true` *inside* both the vector CTE and full-text CTE before `LIMIT 20`. Post-filtering in Python wastes recall and risks leaking retired or cross-tenant policy chunks.
- **Why Hybrid (BM25 + Vector + RRF):** Pure vector search misses exact clinical codes (`ICD-10`, drug names, dosage units); pure BM25 misses paraphrased questions ("side effect threshold" vs. "adverse event escalation"). RRF (`1 / (60 + rank)`) combines both without fragile score normalization.
- **Deterministic Mock Embeddings:** When `LLM_MOCK_MODE=true`, generate deterministic unit-normalized 1536-d vectors from token hashes so `pgvector` HNSW cosine queries run for real in `pytest` at zero cost!

---

## 2. Exact Files to Create / Modify
- `fixtures/clinical_sop_v2.txt` — Updated synthetic clinical guideline raising dosage escalation threshold to `600mg` and retiring `v1`.
- `services/workbench-api/src/workbench_api/db/models.py` + Alembic migration — `CREATE EXTENSION IF NOT EXISTS vector;`, `DocumentChunk` table + `GIN` index on `search_vector` + `HNSW` index on `embedding`.
- `services/workbench-api/src/workbench_api/schemas/rag.py` — `RagSearchRequest`, `RagChunkHit`, `RagSearchResponse`.
- `services/workbench-api/src/workbench_api/services/rag.py` — `chunk_text` (400 tokens / 50 overlap), `embed_texts`, `ingest_document`, `hybrid_search` (RRF), `retire_document`.
- `services/workbench-api/src/workbench_api/services/chat.py` — Automatically call `rag.ingest_document(...)` when files are uploaded.
- `services/workbench-api/src/workbench_api/routers/rag.py` — `POST /api/v1/workbench/rag/search` & `PATCH /api/v1/workbench/documents/{doc_id}/retire`.
- `services/workbench-api/tests/test_day_06.py`.

---

## 3. Concrete Data & API Contracts

### Database Table (`document_chunks`)
`id (UUID PK)`, `tenant_id (TEXT NOT NULL IDX)`, `document_id (UUID FK -> uploaded_files.id)`, `department (TEXT DEFAULT 'general')`, `is_active (BOOL DEFAULT true)`, `chunk_index (INT)`, `content (TEXT)`, `embedding (VECTOR(1536))`, `search_vector (TSVECTOR)`, `metadata_json (JSONB)`, `created_at (TIMESTAMPTZ)`

### Endpoints
- `POST /api/v1/workbench/rag/search`:
  - Request: `{"query": "high dosage escalation threshold", "department": "clinical_ops", "top_k": 5}`
  - Response: `{"hits": [{"chunk_id": "...", "document_id": "...", "content": "...", "rrf_score": 0.032, "vector_rank": 1, "bm25_rank": 1}]}`
- `PATCH /api/v1/workbench/documents/{doc_id}/retire` → sets `uploaded_files.is_active = false` and `document_chunks.is_active = false` atomically.

---

## 4. Step-by-Step Execution Flow (YOU vs. Coding Assistant)

### Phase 1 — YOU (Manual, NO AI) · 20 min
1. [ ] Verify baseline (`make test` green for Days 1–5) and confirm `pgvector` is installed in both `workbench` and `workbench_test`.
2. [ ] Fill in Section 6 (**15-Min Architect Notes**) below:
   - Write out the two CTEs for Hybrid RAG (`vector_hits` using `<=>` and `bm25_hits` using `ts_rank_cd`) and the RRF fusion formula (`1 / (60 + rank)`).
   - Note why `WHERE tenant_id = :t AND is_active = true` **must** sit inside both CTEs (never post-filtered in Python).
   - Note what happens when `PATCH /documents/{v1_id}/retire` runs (must flip `is_active = false` on both `uploaded_files` and `document_chunks` in one transaction).

### Phase 2 — CODING ASSISTANT Jumps In (You Steer & Review) · 90 min
1. [ ] **Step 2A — Plan Only Prompt:**
   > *"We are building Day 6. Read `AGENTS.md`, `docs/ARCHITECTURE.md`, and `docs/plan/day-06.md` (including my Section 6 Architect Notes). Phase 1 (Plan Only): propose `fixtures/clinical_sop_v2.txt`, `document_chunks` migration (with `GIN` and `HNSW` indexes), `services/rag.py` (chunking, deterministic mock embeddings when `LLM_MOCK_MODE=true`, SQL RRF hybrid search, `retire_document`), upload hook, and `test_day_06.py` retired-guideline test. Wait for my approval."*
2. [ ] **Step 2B — [YOU] Approve Plan:** Verify `document_chunks` uses real `pgvector` `Vector(1536)` + `TSVECTOR`, real `GIN` & `HNSW` indexes, and SQL pre-filtering.
3. [ ] **Step 2C — [CODING ASSISTANT] Implements:** Creates `fixtures/clinical_sop_v2.txt`, Alembic migration, `schemas/rag.py`, `services/rag.py`, `routers/rag.py`, hooks ingestion into `services/chat.py`, writes `tests/test_day_06.py`, and runs `make migrate && make test && make openapi`.
4. [ ] **Step 2D — [YOU] Manual Diff Review (High-Touch Day!):** Read **every line** of `services/rag.py`:
   - Confirm `tenant_id` and `is_active = true` are pre-filtered in SQL inside *both* vector and BM25 subqueries.
   - Confirm `retire_document` updates `uploaded_files` and `document_chunks` atomically.
   - Confirm `test_day_06.py` queries real Postgres `pgvector` (no Python mock!).

### Phase 3 — YOU Lead Break, Verify & Commit · 60 min
1. [ ] Run `make test` and run the **Adversarial Review Prompt** on `git diff`.
2. [ ] Inspect your Postgres table & indexes directly:
   ```bash
   docker exec -it workbench-postgres psql -U workbench -d workbench -c "\d document_chunks"
   ```
3. [ ] Manually test via `/docs` Swagger: upload `clinical_sop_v1.txt`, search `"high dosage escalation threshold"`, retire `v1`, upload `clinical_sop_v2.txt`, search again—verify **zero** `v1` chunks return and `v2` (`600mg`) ranks #1!
4. [ ] Fill in Section 6 Reflection, check off Day 6 in `docs/plan/README.md`, and commit:
   ```bash
   git add -A && git commit -m "day-06: Postgres pgvector + tsvector hybrid RAG with RRF and guideline retirement" && git push origin main
   ```

---

## 5. Success Criteria & Verification Tests
- [ ] Uploading a policy doc automatically populates `document_chunks` with both `embedding` and `search_vector`.
- [ ] Hybrid search retrieves both exact policy codes (BM25) and semantic paraphrases (vector).
- [ ] **Verification Test (Retired Guideline Isolation):** Upload `clinical_sop_v1.txt`, call `PATCH /documents/{v1_id}/retire`, upload `clinical_sop_v2.txt`, search `"high dosage escalation threshold"`, and assert **zero** returned chunks come from `v1` and top chunk reflects `v2` (`600mg`).
- [ ] **Manual Check:**
  ```bash
  docker exec -it workbench-postgres psql -U workbench -d workbench -c "\d document_chunks"
  ```

---

## 6. My 15-Min Architect Notes & Day-End Learning Log
### Architect Notes (Fill Before Coding)
- Edge cases I want to watch:

### Day-End 3-Bullet Reflection (Fill After Verify)
- **What I built:**
- **What surprised me / broke:**
- **1 line for Day 21 RFC:**
