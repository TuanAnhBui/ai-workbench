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

## 4. Step-by-Step Build Checklist
- [ ] Create `fixtures/clinical_sop_v2.txt`.
- [ ] Write Alembic migration enabling `vector` extension and creating `document_chunks` with `GIN` + `HNSW` indexes (`make migrate`).
- [ ] Implement `services/rag.py` (chunking, embeddings, SQL RRF `hybrid_search`, `retire_document`).
- [ ] Hook `ingest_document` into file upload in `services/chat.py` and expose `/rag/search` + `/documents/{id}/retire`.
- [ ] Write and run `tests/test_day_06.py`.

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
