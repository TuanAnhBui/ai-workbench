# Day 11 — Automated Dataset Export Pipeline (+ Capstone Drill 5)

- **Time Budget:** 2 hours (15m Architect / 60m Build / 45m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** Hugging Face — *FineWeb / LLM Dataset Curation & Deduplication*
  - **EPUB:** *AI Engineering Ch. 8: Dataset Engineering* + **Capstone Drill 5** (turning everyday sessions into high-signal training/eval datasets; versioned intermediate state).
- **Goal:** Build an automated export pipeline producing clean, PII-redacted, deduplicated OpenAI-format JSONL datasets from successful production runs.
- **Best Practice & Placement Note:** Separate pure transformation logic (PII redaction + exact/near-dedup in `services/dataset_export.py`) from the CLI runner (`scripts/export_dataset.py`) so edge cases are easy to unit-test and reuse in future scheduled batch jobs.

> *Progressive Detail Note: Enrich exact SQL/payload details right after Day 7 based on your live codebase.*

## Exact Files to Create / Modify
- `services/workbench-api/src/workbench_api/services/dataset_export.py` — PII redactor (emails, phones, SSNs, credit cards, API keys `sk-...`, `Bearer ...`, `AKIA...`), exact hash + n-gram Jaccard near-dedup (`>= 0.92`), JSONL formatter.
- `services/workbench-api/scripts/export_dataset.py` — CLI (`cd services/workbench-api && .venv/bin/python scripts/export_dataset.py --tenant-id ... --workflow-id ... --out ../../data/exports/dataset.jsonl`).
- `services/workbench-api/tests/test_day_11.py`.

## Step-by-Step Execution Flow (YOU vs. Coding Assistant)
- **Phase 1 — [YOU — Manual, 15m]:** Run `make test`. List every sensitive pattern your clinical exporter must scrub (MRN, SSN, email, phone, `sk-...`, `Bearer ...`, `AKIA...`) and decide your near-duplicate Jaccard threshold (`0.92`). Fill in Architect Notes below.
- **Phase 2 — [CODING ASSISTANT — Plan & Build, 60m]:** Paste Template 2 (`day-11.md`) → approve Plan → assistant implements pure redaction/dedup transforms in `services/dataset_export.py`, CLI `scripts/export_dataset.py`, and `test_day_11.py`. **[YOU — Review Diff]:** Inspect every regex and dedup step in `dataset_export.py` (make sure failed runs are excluded and secrets are scrubbed before serialization).
- **Phase 3 — [YOU — Break, Verify & Commit, 45m]:** Run `make test`, manually execute `scripts/export_dataset.py` and `grep` the generated `.jsonl` to verify zero raw secrets/emails and valid JSON per line, run Adversarial Review, fill reflection, and commit (`day-11: ...`).

## Success Criteria & Verification Test
- [ ] Exported JSONL validates line-by-line with `{"messages": [...], "metadata": {...}}`.
- [ ] **Verification Test (PII & Dedup Gate):** Seed traces containing a fake API key (`sk-proj-secret1234567890`), email (`ceo@acme.com`), and duplicate trajectories; run exporter and assert zero raw secrets/emails remain, placeholders appear, and duplicates collapse to 1 row.

## 15-Min Architect Notes & Day-End Reflection
- **Architect notes:**
- **Day-end 3 bullets:**
