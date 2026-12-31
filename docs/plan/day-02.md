# Day 2 — Dual Packer: Chat-to-Workflow & SOP-to-Workflow (`from-sop`)

- **Time Budget:** 2 hours (15m Architect / 60m Build / 45m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** 3Blue1Brown — *But what is a GPT? Visual intro to transformers*
  - **EPUB:** *AI Engineering Ch. 2: Understanding Foundation Models* (Sampling, temperature, structured outputs, why probabilistic generation must be constrained into deterministic contracts).
- **Goal:** Compile **either** a multi-turn chat (`/sessions/{id}/pack`) **or** a single uploaded SOP/instruction file (`/workflows/from-sop`) into a strict, validated `WorkflowSpec` JSON saved as `DRAFT`, explicitly separating `deterministic` / `llm` / `human_review` steps and reporting `matched_tools` vs. `missing_tools`.

---

## 1. Best Practices & "Why" Notes
- **Dual Entry Point Sharing One Core Service:** Both `POST /sessions/{id}/pack` and `POST /workflows/from-sop` call the same `PackerService`—giving clinical specialists a 60-second "upload SOP → get structured steps" path alongside interactive chat.
- **Automatic Tool-Gap Analysis (`matched_tools` vs. `missing_tools`):** Passing the catalog of existing Approved Tools into the packer lets it reuse existing tools first and emit a structured `missing_tools` list (name, purpose, expected input/output) that feeds directly into Day 16's sandboxed tool drafter.
- **Schema-Driven Workflow Pages (`slug`, `input_schema`, `output_schema`, `ui_config`):** Enables your future frontend team to render a **dedicated page (`/workflows/:slug`)** for every Approved Clinical Workflow automatically.
- **Safe Declarative `if/else` (`StepCondition`):** Never use Python `eval()` on user rules. A typed `{field, op, value}` predicate is 100% safe and serializable.
- **Relational Governance + JSONB Spec:** Store `status` (`DRAFT | PENDING_DEV_REVIEW | APPROVED | ARCHIVED`), `slug`, `current_version`, `version_lock` as indexed relational columns on `workflows`, and the flexible step array in `workflow_versions.spec_json` (`JSONB`).

---

## 2. Exact Files to Create / Modify
- `services/workbench-api/src/workbench_api/schemas/workflow.py` — `StepCondition`, `MissingToolSpec`, `WorkflowStep`, `WorkflowSpec`, `WorkflowResponse`.
- `services/workbench-api/src/workbench_api/db/models.py` + Alembic migration — `Workflow`, `WorkflowVersion`.
- `services/workbench-api/src/workbench_api/services/packer.py` — `PackerService.pack_from_session(...)` and `PackerService.pack_from_sop(...)` with structured output enforcement (`temperature=0`) + max 2 validation-error retries + tool-gap matching.
- `services/workbench-api/src/workbench_api/routers/workflows.py` — `/sessions/{id}/pack`, `/workflows/from-sop`, `/workflows`, `/workflows/{id}`, `/workflows/by-slug/{slug}`.
- `contracts/workflow_spec.schema.json` — Exported from `WorkflowSpec.model_json_schema()`.
- `apps/workbench-web/src/pages/WorkbenchChat.tsx` — Add **"Pack into Workflow"** button and **"Upload SOP → Auto-Build Workflow"** button showing color-coded steps, `matched_tools`, `missing_tools` badges, and `DRAFT` status.
- `services/workbench-api/tests/test_day_02.py`.

---

## 3. Concrete Data & API Contracts

### `WorkflowSpec` JSON Example
```json
{
  "slug": "clinical-adverse-event-extractor",
  "name": "Clinical Notes Adverse Event & Dosage Extractor",
  "description": "Extracts standardized diagnosis, normalized dosage, and adverse events from clinical notes.",
  "input_schema": {
    "type": "object",
    "properties": {"notes_csv": {"type": "string", "format": "file"}},
    "required": ["notes_csv"]
  },
  "output_schema": {
    "type": "object",
    "properties": {
      "total_notes": {"type": "integer"},
      "severe_adverse_events": {"type": "integer"},
      "annotations": {"type": "array", "items": {"type": "object"}}
    },
    "required": ["total_notes", "severe_adverse_events", "annotations"]
  },
  "ui_config": {"layout": "upload-and-table", "icon": "stethoscope"},
  "constraints": ["Flag dosage > 500mg/day (updated on turn 7)", "Every flag must include verbatim evidence_quote"],
  "matched_tools": ["parse_csv", "search_docs", "format_report"],
  "missing_tools": [
    {"name": "dosage_unit_normalizer", "purpose": "Convert mcg/g/mg dosages deterministically to mg"}
  ],
  "steps": [
    {"step_id": "s1", "step_type": "deterministic", "name": "Parse Clinical Notes CSV", "tool_name": "parse_csv", "input_refs": ["notes_csv"], "output_key": "notes"},
    {"step_id": "s2", "step_type": "deterministic", "name": "Normalize Dosages", "tool_name": "dosage_unit_normalizer", "input_refs": ["notes"], "output_key": "normalized_notes"},
    {"step_id": "s3", "step_type": "llm", "name": "Extract Clinical Annotations", "tool_name": "search_docs", "instruction": "Annotate diagnosis, medication, dosage_mg, adverse_event_flag, and verbatim evidence_quote per active SOP", "input_refs": ["normalized_notes"], "output_key": "annotations"},
    {"step_id": "s4", "step_type": "human_review", "name": "Lead SME Adverse Event Review", "condition": {"field": "annotations.severe_adverse_events", "op": "gt", "value": 0}, "input_refs": ["annotations"], "output_key": "sme_review"}
  ]
}
```

### Endpoints
| Method & Path | Response |
| :--- | :--- |
| `POST /api/v1/workbench/sessions/{session_id}/pack` | `201 Created` (`WorkflowResponse` with `status: "DRAFT"`, `version: 1`) or `422` after retries |
| `POST /api/v1/workbench/workflows/from-sop` | `multipart/form-data` (`sop_file`, optional `sample_output_schema`) → `201 Created` (`DRAFT` v1 with `matched_tools` & `missing_tools`) |
| `GET /api/v1/workbench/workflows` | `200 OK` (list of tenant workflows) |
| `GET /api/v1/workbench/workflows/{workflow_id}` | `200 OK` or `404` |
| `GET /api/v1/workbench/workflows/by-slug/{slug}` | `200 OK` or `404` (contract for future `/workflows/:slug` pages) |

---

## 4. Step-by-Step Execution Flow (YOU vs. Coding Assistant)

### Phase 1 — YOU (Manual, NO AI) · 15 min
1. [ ] Verify clean baseline: `make test` passes Day 1 tests.
2. [ ] Fill in Section 6 (**15-Min Architect Notes**) below:
   - Write down the exact fields you want in `WorkflowSpec` (`slug`, `input_schema`, `output_schema`, `matched_tools`, `missing_tools`, `steps`).
   - Decide how the packer prompt resolves contradictions (latest user turn wins) and how `StepCondition` handles safe `if/else` without `eval()`.
   - Write down the exact 10-turn contradictory chat scenario you'll test (turn 2: `250mg` → turn 7: `500mg`).

### Phase 2 — CODING ASSISTANT Jumps In (You Steer & Review) · 60 min
1. [ ] **Step 2A — Plan Only Prompt:**
   > *"We are building Day 2. Read `AGENTS.md`, `docs/ARCHITECTURE.md`, and `docs/plan/day-02.md` (including my Section 6 Architect Notes). Phase 1 (Plan Only): propose the Pydantic v2 `WorkflowSpec` models, `workflows`/`workflow_versions` migration, dual `PackerService` (`pack_from_session` + `pack_from_sop`), and how `test_day_02.py` proves contradiction resolution and tool-gap detection. Wait for my approval."*
2. [ ] **Step 2B — [YOU] Approve Plan:** Confirm `PackerService` uses `temperature=0`, retries Pydantic validation errors (max 2), and stores `spec_json` in `JSONB`.
3. [ ] **Step 2C — [CODING ASSISTANT] Implements:** Writes `schemas/workflow.py`, DB migration, `services/packer.py`, `routers/workflows.py`, exports `contracts/workflow_spec.schema.json`, adds **"Pack into Workflow"** & **"Upload SOP"** UI buttons, and runs `make migrate && make test && make openapi`.
4. [ ] **Step 2D — [YOU] Manual Diff Review (High-Touch Day!):** Inspect every line of:
   - `schemas/workflow.py` — Verify validators reject duplicate `step_id`s, empty `steps`, and invalid URL slugs.
   - `services/packer.py` — Read the exact system prompt & Pydantic retry loop; make sure no raw `eval()` or unvalidated dict parsing slipped in.

### Phase 3 — YOU Lead Break, Verify & Commit · 45 min
1. [ ] Run `make test` and run the **Adversarial Review Prompt** on `git diff`.
2. [ ] Manually test both paths via `/docs` Swagger or UI (`http://localhost:5173`):
   - Upload `fixtures/clinical_sop_v1.txt` to `POST /api/v1/workbench/workflows/from-sop` and inspect `matched_tools` vs. `missing_tools` (`dosage_unit_normalizer`).
   - Hit `GET /api/v1/workbench/workflows/by-slug/{slug}` and verify the schema-driven workflow contract.
   - Inspect Postgres directly:
     ```bash
     docker exec -it workbench-postgres psql -U workbench -d workbench -c "SELECT slug, status, current_version FROM workflows;"
     ```
3. [ ] Fill in Section 6 Reflection, check off Day 2 in `docs/plan/README.md`, and commit:
   ```bash
   git add -A && git commit -m "day-02: dual chat & SOP-to-workflow packer with tool-gap detection" && git push origin main
   ```

---

## 5. Success Criteria & Verification Tests
- [ ] Both `/sessions/{id}/pack` and `/workflows/from-sop` return a strictly validated `WorkflowSpec` (`201`), never free text, with accurate `matched_tools` and `missing_tools`.
- [ ] `GET /api/v1/workbench/workflows/by-slug/{slug}` returns the workflow spec cleanly.
- [ ] **Verification Test (Contradiction Resolution):** Feed a 10-turn chat where turn 2 sets high-dose threshold to `250mg` and turn 7 updates it to `500mg`; assert packed `WorkflowSpec.constraints` reflects `500mg` and does **not** retain `250mg`.
- [ ] **Manual Check:**
  ```bash
  docker exec -it workbench-postgres psql -U workbench -d workbench -c "SELECT slug, status, current_version FROM workflows;"
  ```

---

## 6. My 15-Min Architect Notes & Day-End Learning Log
### Architect Notes (Fill Before Coding)
- Edge cases I want to watch:

### Day-End 3-Bullet Reflection (Fill After Verify)
- **What I built:**
- **What surprised me / broke:**
- **1 line for Day 21 RFC:**
