# Day 2 — Coding Assistant Task Specs

> **Trigger one task at a time:**
> ```text
> Use the `workbench-task-runner` skill to execute Task T<N> from `docs/plan/day-02/agent-tasks.md`.
> Read `AGENTS.md` and my Design Decisions in `docs/plan/day-02/guide.md` first.
> Plan first and stop for my approval before editing any files.
> ```

---

## Task T2 — `WorkflowSpec` Pydantic Schemas, DB Models & JSON Schema Export
- **Owner:** Coding Assistant (Review Gate: You)
- **Estimated Time:** 25 min
- **Recommended Skills:** `workbench-task-runner`, `/plan`

### 1. Objective
Establish the strict blueprint and database storage for saving versioned draft workflows—so every workflow has a clean structure for steps, conditional rules, human review points, future dedicated web pages, and missing tool gaps.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `services/workbench-api/src/workbench_api/schemas/workflow.py`
  - `services/workbench-api/src/workbench_api/db/models.py` (`Workflow`, `WorkflowVersion`)
  - `services/workbench-api/alembic/versions/...` (new migration)
  - `contracts/workflow_spec.schema.json`
  - `services/workbench-api/tests/test_workflow_schema.py` (unit validation tests)
- **Out of Scope:** `PackerService`, HTTP routes (`T3`), or UI (`T4`).

### 3. Non-Negotiable Constraints
- `Workflow` table: `id (UUID PK)`, `tenant_id (NOT NULL IDX)`, `slug (TEXT NOT NULL)`, `name (TEXT)`, `status (TEXT: DRAFT|PENDING_DEV_REVIEW|APPROVED|ARCHIVED DEFAULT 'DRAFT')`, `current_version (INT DEFAULT 1)`, `version_lock (INT DEFAULT 1)`, `created_at`, with `UNIQUE(tenant_id, slug)`.
- `WorkflowVersion` table: `id (UUID PK)`, `tenant_id (NOT NULL IDX)`, `workflow_id (UUID FK)`, `version (INT)`, `spec_json (JSONB)`, `source_session_id (UUID NULL)`, `created_at`.
- Validators MUST reject: empty `steps`, duplicate `step_id`s, invalid `slug` regex (`^[a-z0-9]+(?:-[a-z0-9]+)*$`), and unknown `StepCondition.op`.

### 4. Concrete Contracts
- `StepCondition(field: str, op: Literal["eq","neq","gt","gte","lt","lte","contains"], value: Any)`
- `MissingToolSpec(name: str, purpose: str, suggested_inputs: dict = {}, suggested_outputs: dict = {})`
- `WorkflowStep(step_id, step_type: Literal["deterministic","llm","human_review"], name, tool_name: Optional[str], instruction: Optional[str], input_refs: list[str], output_key: str, condition: Optional[StepCondition] = None)`
- `WorkflowSpec(slug, name, description, input_schema, output_schema, ui_config, constraints, matched_tools, missing_tools, steps)`

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  make migrate
  cd services/workbench-api && .venv/bin/pytest -v tests/test_workflow_schema.py
  ```
- **Pass Criteria:**
  - [ ] `make migrate` applies cleanly.
  - [ ] `test_workflow_schema.py` proves valid specs pass and duplicate `step_id` / empty `steps` / bad `slug` fail with `ValidationError`.
  - [ ] `contracts/workflow_spec.schema.json` contains valid JSON Schema.

---

## Task T3 — Dual `PackerService` (`pack` + `from-sop`) & Workflow Routes
- **Owner:** Coding Assistant (Review Gate: You — High-Touch!)
- **Estimated Time:** 35 min
- **Recommended Skills:** `workbench-task-runner`, `/plan`

### 1. Objective
Let users automatically convert either a multi-turn chat (honoring their latest corrections when they change their mind) or a single uploaded SOP document into a saved draft workflow that lists both matched and missing tools.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `services/workbench-api/src/workbench_api/services/packer.py`
  - `services/workbench-api/src/workbench_api/routers/workflows.py`
  - `services/workbench-api/src/workbench_api/main.py` (register `workflows.router`)
  - `services/workbench-api/src/workbench_api/llm/client.py` (add structured JSON completion helper + deterministic mock support for contradiction & SOP tests)
  - `services/workbench-api/tests/test_day_02.py`
- **Out of Scope:** Eval runner (Day 3), Approval Gate (Day 5), or UI (`T4`).

### 3. Non-Negotiable Constraints
- Route all LLM calls through `llm/client.py` with `temperature=0`.
- Retry up to 2 times when Pydantic validation fails, passing validation error messages back; return HTTP `422` if still invalid.
- Never return free unparsed text; always save validated specs as `status="DRAFT"`, `version=1`, scoped by `identity.tenant_id`.
- Compare required step tools against known built-in tool names (`parse_csv`, `search_docs`, `web_search`, `calculate_totals`, `flag_violations`, `format_report`) to populate `matched_tools` vs. `missing_tools`.

### 4. Concrete Contracts (`/api/v1/workbench`)
- `POST /api/v1/workbench/sessions/{session_id}/pack` → `201 WorkflowResponse` (or `404` / `422`)
- `POST /api/v1/workbench/workflows/from-sop` (`multipart/form-data`: `file`, optional `sample_output_schema`) → `201 WorkflowResponse`
- `GET /api/v1/workbench/workflows` → `200 list[WorkflowResponse]`
- `GET /api/v1/workbench/workflows/{workflow_id}` → `200 WorkflowResponse` (or `404`)
- `GET /api/v1/workbench/workflows/by-slug/{slug}` → `200 WorkflowResponse` (or `404`)

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  make test
  make openapi
  ```
- **Pass Criteria:**
  - [ ] **Contradiction Test:** 10-turn chat sets high-dose threshold to `250mg` on turn 2 and `500mg` on turn 7 → packed `WorkflowSpec.constraints` contains `500mg` and NOT `250mg`.
  - [ ] **SOP Upload Test:** Uploading `fixtures/clinical_sop_v1.txt` to `/workflows/from-sop` returns `201` with `DRAFT` status, `deterministic` + `llm` + `human_review` steps, and populates `matched_tools` + `missing_tools`.
  - [ ] `GET /workflows/by-slug/{slug}` resolves the saved workflow cleanly.

---

## Task T4 — Pack & Upload-SOP UI Controls
- **Owner:** Coding Assistant (Verify Gate: You + `/browser`)
- **Estimated Time:** 20 min
- **Recommended Skills:** `workbench-task-runner`, `modern-web-guidance`, `/browser`

### 1. Objective
Give users buttons right in the chat screen to pack a conversation or upload an SOP into a draft workflow, and visually inspect the generated steps and any missing tools.

### 2. Exact Scope & Files
- **Create / Modify:**
  - `apps/workbench-web/src/api/client.ts` (add `packSession`, `createWorkflowFromSop`, `listWorkflows`)
  - `apps/workbench-web/src/pages/WorkbenchChat.tsx`
- **Out of Scope:** Eval UI (Day 5) or Backend files.

### 3. Non-Negotiable Constraints
- Follow `modern-web-guidance` for accessible buttons, loading states, and error alerts.

### 4. Concrete Contracts
- Consumes `POST /sessions/{id}/pack` and `POST /workflows/from-sop` per `contracts/openapi.json`.

### 5. Verification Command & Binary Pass Criteria
- **Commands:**
  ```bash
  cd apps/workbench-web && npm run build
  ```
- **Pass Criteria:**
  - [ ] `npm run build` succeeds with zero TypeScript errors.
  - [ ] Live browser test shows packed workflow steps, `slug`, `DRAFT` badge, and `missing_tools` clearly.
