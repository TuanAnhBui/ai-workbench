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

## 4. Step-by-Step Build Checklist
- [ ] Define `StepCondition`, `MissingToolSpec`, `WorkflowStep`, and `WorkflowSpec` in `schemas/workflow.py` (enforce unique `step_id`s, valid URL `slug`, >= 1 step).
- [ ] Add `workflows` (`UNIQUE(tenant_id, slug)`) and `workflow_versions` migration (`make migrate`).
- [ ] Implement `PackerService` (`pack_from_session` + `pack_from_sop`) with `temperature=0`, tool-gap detection, and up to 2 Pydantic retry loops.
- [ ] Expose routes in `routers/workflows.py`, register in `main.py`, export `contracts/workflow_spec.schema.json` & `contracts/openapi.json`.
- [ ] Wire **"Pack into Workflow"** & **"Upload SOP"** buttons in `WorkbenchChat.tsx`.
- [ ] Write and run `tests/test_day_02.py`.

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
