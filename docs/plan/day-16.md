# Day 16 — Docker Sandbox, Dev Review Queue & Tool Promotion (+ Drill 7)

- **Time Budget:** 3 hours (Heavy Security + UI Day: 20m Architect / 90m Build / 60m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** Visual walkthrough of *Production AI Architecture, Guardrails & Model Gateways*
  - **EPUB:** *AI Engineering Ch. 10 + Epilogue* + **Capstone Drill 7** (OCC & idempotency; sandboxing AI-drafted unapproved tools safely; end-to-end guardrails/routing/feedback).
- **Goal:** Draft `UNAPPROVED` Python tools (e.g., `dosage_unit_normalizer`) via `ModelGateway`, test them strictly inside an isolated Docker container (`--network=none --read-only`), and provide a Developer Review Queue UI (`role == "developer"`) where promoting the final queued tool on a `PENDING_DEV_REVIEW` workflow automatically transitions that workflow to **`APPROVED`**.
- **Best Practice & Placement Note:** Never run AI-generated Python with `exec()` on the host, and **never** mount `/var/run/docker.sock` inside AKS pods! Isolate container execution behind a `SandboxRunner` interface (`DockerSandboxRunner` locally → **Azure Container Apps Dynamic Sessions** or K8s gVisor Jobs on AKS).

> *Progressive Detail Note: Enrich exact SQL/payload details right after Day 14 based on your live codebase.*

## Exact Files to Create / Modify
- `fixtures/malicious_tool.py` — attempts `urllib.request.urlopen("https://example.com")`, reads `os.environ`, and writes `/escape.txt`.
- `services/workbench-api/src/workbench_api/services/sandbox.py` — `SandboxRunner` interface + `DockerSandboxRunner` (`docker run --rm --network=none --read-only --memory=256m --cpus=0.5 --pids-limit=64 --user 65534:65534`, 5s timeout, empty env).
- `services/workbench-api/src/workbench_api/routers/tools.py` — `POST /tools/draft`, `GET /tools/review-requests` (developer queue populated by Day 5 SME approvals), `POST /tools/{id}/test-sandbox`, `POST /tools/{id}/promote` (auto-transitions `PENDING_DEV_REVIEW` → `APPROVED` once all referenced tools are promoted), `POST /tools/{id}/reject` (returns workflow to `DRAFT` with reason).
- `apps/workbench-web/src/pages/ToolReview.tsx` — Developer review queue showing SME-approved workflows waiting for tool review, drafted Python code, schema, **"Test in Sandbox"**, and **"Promote" / "Reject"**.
- `services/workbench-api/tests/test_day_16.py`.

## Success Criteria & Verification Test
- [ ] A harmless drafted clinical tool (`dosage_unit_normalizer`, e.g., `500 mcg` → `0.5 mg`) executes in the sandbox and returns valid JSON.
- [ ] **Verification Test 1 (Security Escape Test):** Run `fixtures/malicious_tool.py` in `DockerSandboxRunner`; assert outbound HTTP fails (`--network=none`), `os.environ` leaks zero host secrets, writing `/` fails (`--read-only`), and an infinite loop is killed within ~5s (`timed_out == True`).
- [ ] **Verification Test 2 (SME → Dev Promotion Handshake):** Take a `PENDING_DEV_REVIEW` workflow referencing `dosage_unit_normalizer`; verify `GET /tools/review-requests` lists it; promote the tool as `developer` and assert the workflow automatically flips to `APPROVED` and becomes runnable.

## 15-Min Architect Notes & Day-End Reflection
- **Architect notes:**
- **Day-end 3 bullets:**
