# Day 6 Guide — Multi-Model Postgres Schema & Hybrid RAG

## Day Objective
Build a production-grade Hybrid RAG layer inside PostgreSQL combining `pgvector` cosine similarity (HNSW) + `tsvector` BM25 full-text search (GIN) fused with Reciprocal Rank Fusion (RRF), strict SQL metadata pre-filtering (`tenant_id`, `department`, `is_active=true`), and atomic clinical guideline retirement so outdated SOPs are **never** retrieved.

- **Time Budget:** 3 hours (Heavy SQL & Indexing Day)
- **Morning Study Bridge:**
  - **YouTube (15m):** ByteByteGo — *SQL vs NoSQL / Graph Databases Explained*
  - **EPUB:** *DDIA Ch. 3: Data Models and Query Languages* (Relational vs. document vs. graph; matching storage structures & indexes to access patterns).
- **Agent Spec File:** [agent-tasks.md](agent-tasks.md)

---

## Task Execution Map (Build Strictly in Order: `T1` → `T4`)

| Task | Owner | Time | What We Build / Do | Recommended Skills / Commands | Gate Before Next Task |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **T1** | **YOU (Manual)** | 20m | Verify baseline + `pgvector`; author `fixtures/clinical_sop_v2.txt`; sketch SQL CTE + RRF math | Manual SQL/data-model design + `/grill-me` | `clinical_sop_v2.txt` exists; CTE sketch filled below |
| **T2** | **AGENT** → **YOU Review** | 40m | `document_chunks` migration (`vector` ext, `GIN` + `HNSW` indexes) + chunking & deterministic embedding pipeline in `services/rag.py` | `workbench-task-runner`, `/plan` | `make migrate` + ingestion test populates both `embedding` & `search_vector` |
| **T3** | **AGENT** → **YOU Review** | 50m | SQL RRF `hybrid_search`, `retire_document`, upload auto-ingest hook, `/rag/search` + `/documents/{id}/retire` + `test_day_06.py` | `workbench-task-runner`, `/plan` | `make test` proves 0 retired `v1` chunks ever returned |
| **T4** | **YOU (Manual)** | 45m | Break, Audit (`workbench-adversarial-review`), inspect `\d document_chunks` & `EXPLAIN`, reflect & commit | `workbench-adversarial-review`, `psql`, `curl` | 0 blockers; `day-06` pushed to `main` |

---

## Best-Practice & "Why" Notes
- **Pre-Filter in SQL, NEVER Post-Filter in Python:** Put `WHERE tenant_id = :t AND is_active = true` inside **both** the vector CTE and BM25 CTE before `LIMIT 20`. Post-filtering in Python destroys recall and risks leaking retired or cross-tenant clinical guidelines.
- **Why Hybrid (BM25 + Vector + RRF):** Vector search captures semantic paraphrases ("side effect threshold" ↔ "adverse event escalation"); BM25 captures exact clinical codes (`ICD-10`, drug names, `600mg`). RRF (`1 / (60 + rank)`) fuses both cleanly.
- **Deterministic Mock Embeddings (`LLM_MOCK_MODE=true`):** Unit-normalized hash embeddings let `pgvector` HNSW cosine queries execute for real in `pytest` at zero API cost!

---

## YOUR Manual Tasks & Review Gates

### Task T1 — Author `clinical_sop_v2.txt` & Sketch RRF SQL `[YOU — Manual · 20m]`
1. [ ] Confirm baseline: `make test` passes Days 1–5.
2. [ ] Create **`fixtures/clinical_sop_v2.txt`** (100% synthetic): update the high-dosage escalation threshold from `500mg` (`v1`) to **`600mg`** (`v2`) and note `v1` is superseded.
3. [ ] Fill in **My Design Decisions** below (chunk size/overlap, exact RRF `k=60` formula, how `retire_document` atomically updates both tables).

### Your Diff Review Gates (High-Touch Day!)
- **After T2:** Inspect Alembic migration (`CREATE EXTENSION IF NOT EXISTS vector;`, `GIN`, `HNSW` indexes) and `chunk_text` / deterministic embedding unit-norm logic.
- **After T3:** Read **every SQL line** in `services/rag.py`:
  - Verify `WHERE tenant_id = :tenant_id AND is_active = true` is inside **both** `vector_hits` and `bm25_hits` CTEs.
  - Verify `retire_document` sets `is_active = false` on both `uploaded_files` and `document_chunks` in one transaction.
  - Verify `test_day_06.py` runs against real `workbench_test` `pgvector` (zero mocks).

### Task T4 — Break, Audit, Verify & Commit `[YOU — Manual · 45m]`
1. [ ] Run `make test` and Prompt 2 (`workbench-adversarial-review`) on `git diff`.
2. [ ] Inspect indexes directly in Postgres:
   ```bash
   docker exec -it workbench-postgres psql -U workbench -d workbench -c "\d document_chunks"
   ```
3. [ ] Manually test via Swagger (`/docs`): upload `clinical_sop_v1.txt` → search `"high dosage escalation threshold"` → retire `v1` → upload `clinical_sop_v2.txt` → search again → confirm **0 chunks from `v1`** and top hit cites **`600mg` (`v2`)**.
4. [ ] Fill in Reflection below, check off Day 6 in `docs/plan/README.md`, and commit:
   ```bash
   git add -A && git commit -m "day-06: Postgres pgvector + tsvector hybrid RAG with RRF and guideline retirement" && git push origin main
   ```

---

## My Design Decisions (T1) & Day-End Reflection
### My Design Decisions (T1)
- Chunk size / overlap & RRF k constant:
- SQL pre-filter invariants:

### Day-End 3-Bullet Reflection (T4)
- **What I built:**
- **What surprised me / broke:**
- **1 line for Day 21 RFC:**
