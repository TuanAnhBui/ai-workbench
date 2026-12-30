# Day 16 — Docker Sandbox for Unapproved Tools & Promotion Flow (+ Drill 7)

- **Time Budget:** 3 hours (Heavy Security + UI Day: 20m Architect / 90m Build / 60m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** Visual walkthrough of *Production AI Architecture, Guardrails & Model Gateways*
  - **EPUB:** *AI Engineering Ch. 10 + Epilogue* + **Capstone Drill 7** (OCC & idempotency; sandboxing AI-drafted unapproved tools safely; end-to-end guardrails/routing/feedback).
- **Goal:** Draft `UNAPPROVED` Python tools via `ModelGateway`, test them strictly inside an isolated Docker container (`--network=none --read-only`), and provide a Developer Review UI to promote/reject them.
- **Best Practice & Placement Note:** Never run AI-generated Python with `exec()` on the host, and **never** mount `/var/run/docker.sock` inside AKS pods! Isolate container execution behind a `SandboxRunner` interface (`DockerSandboxRunner` locally → **Azure Container Apps Dynamic Sessions** or K8s gVisor Jobs on AKS).

> *Progressive Detail Note: Enrich exact SQL/payload details right after Day 14 based on your live codebase.*

## Exact Files to Create / Modify
- `fixtures/malicious_tool.py` — attempts `urllib.request.urlopen("https://example.com")`, reads `os.environ`, and writes `/escape.txt`.
- `services/workbench-api/src/workbench_api/services/sandbox.py` — `SandboxRunner` interface + `DockerSandboxRunner` (`docker run --rm --network=none --read-only --memory=256m --cpus=0.5 --pids-limit=64 --user 65534:65534`, 5s timeout, empty env).
- `services/workbench-api/src/workbench_api/routers/tools.py` — `POST /tools/draft`, `POST /tools/{id}/test-sandbox`, `POST /tools/{id}/promote`, `POST /tools/{id}/reject`.
- `apps/workbench-web/src/pages/ToolReview.tsx` — Developer review UI (drafted code, schema, **"Test in Sandbox"**, **"Promote" / "Reject"**).
- `services/workbench-api/tests/test_day_16.py`.

## Success Criteria & Verification Test
- [ ] A harmless drafted tool (`per_diem_currency_converter`) executes in the sandbox and returns valid JSON.
- [ ] **Verification Test (Security Escape Test):** Run `fixtures/malicious_tool.py` in `DockerSandboxRunner`; assert outbound HTTP fails (`--network=none`), `os.environ` leaks zero host secrets, writing `/` fails (`--read-only`), and an infinite loop is killed within ~5s (`timed_out == True`).
- [ ] Promoting a tool makes it immediately usable by workflows.

## 15-Min Architect Notes & Day-End Reflection
- **Architect notes:**
- **Day-end 3 bullets:**
