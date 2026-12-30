# Day 19 — Real-Time Event Stream, Live SSE Progress UI & Analytics Consumer

- **Time Budget:** 3 hours (Heavy Streaming + UI Day: 20m Architect / 90m Build / 60m Break & Verify)
- **Morning Study Bridge:**
  - **YouTube (15m):** ByteByteGo — *How Kafka Works / Event-Driven Architecture*
  - **EPUB:** *DDIA Ch. 11–12: Batch & Stream Processing* (Append-only event logs, decoupled multi-consumer fan-out).
- **Goal:** Publish workflow lifecycle events to Redis Streams (`stream:tenant:{tenant_id}:runs`), stream live step progress to `apps/workbench-web` via SSE, and run an independent real-time analytics consumer group on the same stream.
- **Best Practice & Placement Note:** Document the event envelope in `contracts/events.schema.json` (`event_id`, `tenant_id`, `run_id`, `event_type`, `timestamp`, `source="ai-workbench"`, `payload`). Keeping Redis Streams behind `services/events.py` makes bridging to Azure Event Hubs / Kafka on AKS a 1-file adapter swap.

> *Progressive Detail Note: Enrich exact SQL/payload details right after Day 14 based on your live codebase.*

## Exact Files to Create / Modify
- `contracts/events.schema.json` — standard platform event envelope schema.
- `services/workbench-api/src/workbench_api/services/events.py` — Redis Streams producer (`XADD`), SSE reader (replaying prior events for late joiners), and background analytics consumer group (`XREADGROUP` updating `tenant:{t}:stats:*`).
- `services/workbench-api/src/workbench_api/main.py` — start/stop analytics consumer in `lifespan`.
- `services/workbench-api/src/workbench_api/routers/{runs,metrics}.py` — `GET /api/v1/workbench/runs/{run_id}/stream` (SSE) & `GET /api/v1/workbench/metrics/realtime`.
- `apps/workbench-web/src/{api/client.ts,pages/WorkflowRunner.tsx}` — live step-by-step SSE progress timeline.
- `services/workbench-api/tests/test_day_19.py`.

## Success Criteria & Verification Test
- [ ] Running a 5-step workflow emits ordered `run_started` → `step_started` → `tool_called` → `step_completed` → `run_finished` events.
- [ ] **Verification Test (Multi-Consumer Fan-Out):** Consume `/runs/{id}/stream` via SSE while a workflow runs; assert SSE delivers all events in real time **and** `/metrics/realtime` independently increments run/token counters.
- [ ] Live progress steps animate in real time in `apps/workbench-web`.

## 15-Min Architect Notes & Day-End Reflection
- **Architect notes:**
- **Day-end 3 bullets:**
