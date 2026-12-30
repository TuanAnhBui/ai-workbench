# Day 2 — Structured Chat-to-Workflow Packer

- **Time Budget:** 2 hours (15m Architect / 60m Build / 45m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** 3Blue1Brown — *But what is a GPT? Visual intro to transformers*
  - **EPUB:** *AI Engineering Ch. 2: Understanding Foundation Models* (Sampling, temperature, structured outputs, why probabilistic generation must be constrained into deterministic contracts).
- **Goal:** Compile a messy multi-turn user chat + uploaded file metadata into a strict, validated `WorkflowSpec` JSON saved as `DRAFT`, with schema-driven fields for future dedicated workflow pages, safe `if/else` conditions, and `human_review` steps.

---

## 1. Best Practices & "Why" Notes
- **Separate Deterministic vs. LLM Steps:** Never pack a workflow as one giant prompt. File parsing, math, and API calls belong in `deterministic` steps; judgment/summarization belongs in `llm` steps.
- **Schema-Driven Workflow Pages (`slug`, `input_schema`, `output_schema`, `ui_config`):** Adding these fields now costs 10 lines of Pydantic and enables your future frontend team to render a **dedicated page (`/workflows/:slug`)** for every Approved Workflow automatically.
- **Safe Declarative `if/else` (`StepCondition`):** Never use Python `eval()` on user-defined rules. A typed `{field, op, value}` predicate is 100% safe, serializable, and easy to inspect in UI.
- **Relational Governance + JSONB Spec:** Store `status`, `slug`, `current_version`, `version_lock` as indexed relational columns on `workflows`, and the flexible step array in `workflow_versions.spec_json` (`JSONB`).

---

## 2. Exact Files to Create / Modify
- `services/workbench-api/src/workbench_api/schemas/workflow.py` — `StepCondition`, `WorkflowStep`, `WorkflowSpec`, `WorkflowResponse`.
- `services/workbench-api/src/workbench_api/db/models.py` + Alembic migration — `Workflow`, `WorkflowVersion`.
- `services/workbench-api/src/workbench_api/services/packer.py` — `PackerService` with structured output enforcement (`temperature=0`) + max 2 validation-error retries.
- `services/workbench-api/src/workbench_api/routers/workflows.py` — `/sessions/{id}/pack`, `/workflows`, `/workflows/{id}`, `/workflows/by-slug/{slug}`.
- `contracts/workflow_spec.schema.json` — Exported from `WorkflowSpec.model_json_schema()`.
- `apps/workbench-web/src/pages/WorkbenchChat.tsx` — Add **"Pack into Workflow"** button showing color-coded `deterministic` / `llm` / `human_review` steps + `DRAFT` badge.
- `services/workbench-api/tests/test_day_02.py`.

---

## 3. Concrete Data & API Contracts

### `WorkflowSpec` JSON Example
```json
{
  "slug": "monthly-expense-auditor",
  "name": "Monthly Expense Policy Auditor",
  "description": "Checks uploaded monthly expenses against active policy rules.",
  "input_schema": {
    "type": "object",
    "properties": {"expenses_csv": {"type": "string", "format": "file"}},
    "required": ["expenses_csv"]
  },
  "output_schema": {
    "type": "object",
    "properties": {
      "grand_total": {"type": "number"},
      "flagged_total": {"type": "number"},
      "violations": {"type": "array", "items": {"type": "object"}}
    },
    "required": ["grand_total", "flagged_total", "violations"]
  },
  "ui_config": {"layout": "upload-and-report", "icon": "receipt"},
  "constraints": ["Meal cap is $80 (updated on turn 7)", "Receipt required over $25"],
  "steps": [
    {"step_id": "s1", "step_type": "deterministic", "name": "Parse CSV", "tool_name": "parse_csv", "input_refs": ["expenses_csv"], "output_key": "rows"},
    {"step_id": "s2", "step_type": "llm", "name": "Check Policy Violations", "tool_name": "search_docs", "instruction": "Flag expenses violating active policy", "input_refs": ["rows"], "output_key": "violations"},
    {"step_id": "s3", "step_type": "human_review", "name": "VP Approval", "condition": {"field": "totals.grand_total", "op": "gt", "value": 10000}, "input_refs": ["violations"], "output_key": "approval"}
  ]
}
```

### Endpoints
| Method & Path | Response |
| :--- | :--- |
| `POST /api/v1/workbench/sessions/{session_id}/pack` | `201 Created` (`WorkflowResponse` with `status: "DRAFT"`, `version: 1`) or `422` if validation fails after retries |
| `GET /api/v1/workbench/workflows` | `200 OK` (list of tenant workflows) |
| `GET /api/v1/workbench/workflows/{workflow_id}` | `200 OK` or `404` |
| `GET /api/v1/workbench/workflows/by-slug/{slug}` | `200 OK` or `404` (contract for future `/workflows/:slug` pages) |

---

## 4. Step-by-Step Build Checklist
- [ ] Define `StepCondition`, `WorkflowStep`, and `WorkflowSpec` in `schemas/workflow.py` (enforce unique `step_id`s, valid URL `slug`, >= 1 step).
- [ ] Add `workflows` (`UNIQUE(tenant_id, slug)`) and `workflow_versions` migration (`make migrate`).
- [ ] Implement `PackerService` instructing the LLM to resolve contradictions using the **latest** user turn, with `temperature=0` and up to 2 Pydantic retry loops.
- [ ] Expose routes in `routers/workflows.py`, register in `main.py`, export `contracts/workflow_spec.schema.json` & `contracts/openapi.json`.
- [ ] Wire **"Pack into Workflow"** button in `WorkbenchChat.tsx`.
- [ ] Write and run `tests/test_day_02.py`.

---

## 5. Success Criteria & Verification Tests
- [ ] Packing a session returns a strictly validated `WorkflowSpec` (`201`), never free text.
- [ ] `GET /api/v1/workbench/workflows/by-slug/{slug}` returns the workflow spec cleanly.
- [ ] **Verification Test (Contradiction Resolution):** Feed a 10-turn chat where turn 2 sets meal cap to `\$50` and turn 7 changes it to `\$80`; assert packed `WorkflowSpec.constraints` reflects `\$80` and does **not** retain `\$50`.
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
