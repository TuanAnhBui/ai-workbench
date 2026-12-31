# Day 0: Platform-Ready Repo Structure & Environment Setup Guide

This guide walks you through setting up the **AI Workbench** repository and local environment yourself before Day 1. Every structural choice is explained with **why it matters**—both for clean daily builds and for seamlessly integrating this workbench into a larger, unified company-wide platform later.

---

## 1. Platform-Ready Repository Structure

```text
ai-workbench/
├── AGENTS.md                           # Rules automatically read by coding assistants
├── templates/
│   └── skills/                         # Copy into your implementation repo's .agents/skills/ (or .claude/skills/)
│       ├── workbench-task-runner/SKILL.md
│       └── workbench-adversarial-review/SKILL.md
├── Makefile                            # Standard dev commands (up, down, migrate, test, openapi)
├── .gitignore                          # Excludes .env, venvs, node_modules, local trace data
├── .env.example                        # Safe template of all required environment variables
│
├── infra/
│   ├── docker-compose.yml              # Local Postgres 16 (pgvector), Redis 7, and SearXNG
│   └── searxng/
│       └── settings.yml                # Enables JSON API format for self-hosted web_search
│
├── contracts/                          # Public integration surface for platform & frontend teams
│   ├── openapi.json                    # Auto-exported FastAPI OpenAPI 3.1 contract
│   ├── workflow_spec.schema.json       # Exported Pydantic JSON Schema for WorkflowSpec
│   └── events.schema.json              # Event envelope schema (Redis Streams / future Kafka)
│
├── fixtures/                           # Synthetic clinical datasets (100% fake, zero real PHI)
│   ├── clinical_sop_v1.txt
│   ├── clinical_sop_v2.txt
│   ├── clinical_notes_batch1.csv
│   ├── clinical_notes_batch2.csv
│   ├── eval_cases.json
│   └── malicious_tool.py
│
├── services/
│   └── workbench-api/                  # Deployable backend microservice
│       ├── pyproject.toml              # Python deps, ruff/pytest config, package metadata
│       ├── alembic.ini                 # Alembic DB migration config
│       ├── alembic/                    # Versioned SQL migrations
│       ├── scripts/                    # Offline/batch CLIs (check_tool_compat, export_dataset)
│       ├── tests/                      # test_health.py, test_day_01.py ... test_day_21_e2e.py
│       └── src/
│           └── workbench_api/          # Importable Python package (never collides with `app`)
│               ├── __init__.py
│               ├── main.py             # FastAPI app factory, lifespan, /healthz, /readyz
│               ├── config.py           # Pydantic BaseSettings (env vars)
│               ├── auth/
│               │   └── provider.py     # Pluggable IdentityProvider (headers now -> SSO/JWT later)
│               ├── db/
│               │   ├── base.py         # SQLAlchemy DeclarativeBase + TenantMixin
│               │   ├── session.py      # Async engine + primary/replica session factories
│               │   └── models.py       # ORM models (control plane, traces, checkpoints, audit)
│               ├── schemas/            # Pydantic v2 API & domain contracts (decoupled from ORM!)
│               ├── middleware/         # request_id, latency, tenant, rate_limit
│               ├── llm/                # client.py -> gateway.py -> guardrails.py
│               ├── tools/              # Built-in Approved Tools (parse_csv, search_docs, etc.)
│               ├── services/           # Business logic (chat, packer, evals, rag, executor...)
│               └── routers/            # Thin HTTP/SSE route handlers (/api/v1/workbench/...)
│
├── apps/
│   └── workbench-web/                  # Thin Vite + React + TS reference frontend
│       ├── package.json
│       └── src/
│           ├── api/client.ts           # Typed HTTP + SSE client aligned with contracts/openapi.json
│           └── pages/                  # WorkbenchChat, WorkflowRunner, ToolReview, AdminMetrics
│
└── docs/
    ├── ARCHITECTURE.md                 # Master system design blueprint
    ├── REPO_AND_ENV_SETUP.md           # This file
    ├── AI_WORKFLOW_PLAYBOOK.md         # Daily human + coding assistant playbook
    ├── RFC_AI_WORKBENCH.md             # Day 21 deliverable (2-page Architecture RFC)
    └── plan/                           # README.md + day-01/{guide.md,agent-tasks.md} ... day-21.md
```

---

## 2. Engineering Best Practices & *Why* This Layout Works

Understanding *why* files live where they do is half of system design:

1. **`services/` + `apps/` + `contracts/` (Platform-Ready Monorepo Pattern)**
   - *Why:* Generic folders like `backend/` and `frontend/` collide the moment you merge into a company monorepo or deploy alongside other teams' services. Putting the API under `services/workbench-api/` and the UI under `apps/workbench-web/` means either can be lifted into a unified company platform or replaced independently (like when your frontend team builds the branded UI).
   - *Why `contracts/`?* Treating `openapi.json` and JSON Schemas as versioned artifacts lets your frontend team and platform team integrate against explicit contracts without reading your Python internals.

2. **Python `src/` Layout (`services/workbench-api/src/workbench_api/`)**
   - *Why:* If you put `app/` at the project root, `pytest` can accidentally import your local folder instead of the installed package, hiding broken packaging and import bugs. Using `src/workbench_api/` with an editable install (`pip install -e .` or `uv pip install -e .`) guarantees tests run against the exact package structure deployed in Docker/production, and `workbench_api` will never collide with another service's `app` package.

3. **Strict 4-Layer Backend Separation (`routers/` → `services/` → `db/` + `schemas/`)**
   - **`routers/` (Transport Layer):** Parses HTTP requests, enforces auth/RBAC dependencies, calls one service method, and returns a Pydantic response. **No SQL queries or LLM calls here.**
   - **`services/` (Domain Layer):** Holds all business logic (packing workflows, running evals, hybrid RAG, checkpointing). Easily callable from HTTP routes, background workers, or CLI scripts (`scripts/`).
   - **`db/models.py` vs. `schemas/` (Storage vs. API Contract):** Never return raw SQLAlchemy ORM objects directly from FastAPI endpoints. Keeping Pydantic `schemas/` separate lets you evolve DB columns (DDIA Ch. 5!) without accidentally breaking frontend JSON payloads.

4. **Pluggable `auth/provider.py` Seam**
   - *Why:* Today you don't want to burn 3 days wiring up corporate Okta/Keycloak SSO. Instead, every router depends on `get_identity() -> IdentityContext(tenant_id, user_id, role)`. In MVP mode (`AUTH_MODE=header`), it reads `X-Tenant-Id`, `X-User-Id`, `X-User-Role`. When integrating into the unified company platform (`AUTH_MODE=jwt`), you swap **one file** to verify gateway JWTs—zero router or service changes.

5. **Gateway-Friendly Routing (`/api/v1/workbench/...`) + Health Probes (`/healthz`, `/readyz`)**
   - *Why:* Behind a corporate API Gateway (Kong, Envoy, ALB), a clean path prefix (`/api/v1/workbench/...`) allows path-based routing without collisions. `/healthz` checks process liveness (fast, no DB), while `/readyz` checks Postgres + Redis connectivity (used by Kubernetes/load balancers before sending traffic).

6. **`infra/` Separation + `Makefile` Command Contract**
   - *Why:* Keeping `docker-compose.yml` in `infra/` leaves room for future `Dockerfile`, Kubernetes/Helm charts, or Terraform files. A root `Makefile` gives you (and future teammates) one memorable set of commands (`make up`, `make test`, `make migrate`, `make openapi`) regardless of underlying tools.

---

## 3. Fresher-Friendly Step-by-Step Environment Setup (Windows Devbox via WSL2)

> **Why WSL2 (Ubuntu) on Windows?** Our `Makefile`, `cat << 'EOF'` blocks, `.venv/bin/...` paths, and Day 16 Docker sandbox commands all expect a Linux shell. Using **WSL2 (Ubuntu)** on your Windows devbox gives you a real Linux terminal inside Windows while Docker Desktop handles containers seamlessly.

---

### Step 0: One-Time Windows Devbox Setup

#### 0.1 Enable WSL2 (Ubuntu) in Windows
1. Open **PowerShell as Administrator** (Start Menu → search *PowerShell* → *Run as Administrator*) and run:
   ```powershell
   wsl --install
   ```
2. **Restart your Windows machine** if prompted.
3. Open **Ubuntu** from the Start Menu and create your Linux username & password when asked.
4. *(Tip for VS Code / Cursor users)*: Install the **WSL** extension, then open your project inside WSL (`code .` from the Ubuntu terminal).

#### 0.2 Install Docker Desktop for Windows (with WSL2 Integration)
1. Download and install **Docker Desktop for Windows**: https://www.docker.com/products/docker-desktop/
2. Open **Docker Desktop**, go to **Settings → General**, and verify **Use the WSL 2 based engine** is checked.
3. Go to **Settings → Resources → WSL Integration**, toggle **ON** for **Ubuntu**, and click **Apply & Restart**.
4. Wait until Docker Desktop shows **Engine running** in the bottom-left corner.

#### 0.3 Install Git, `make`, `curl`, `uv`, Python 3.11, and Node.js 20+ (Inside Ubuntu WSL2)
Open your **Ubuntu (WSL2)** terminal and run:

```bash
# 1. Update apt and install basic build tools + git + make
sudo apt-get update && sudo apt-get install -y git make curl unzip ca-certificates

# 2. Prevent Windows CRLF line-ending issues in Git
git config --global core.autocrlf input

# 3. Install uv (fast Python package & virtualenv manager) and Python 3.11
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.local/bin/env 2>/dev/null || export PATH="$HOME/.local/bin:$PATH"
uv python install 3.11

# 4. Install Node.js 20 LTS (needed for the Vite + React reference frontend)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Verify every tool works in your **Ubuntu (WSL2)** terminal:
```bash
git --version          # e.g. git version 2.4x.x
make --version         # GNU Make 4.x
uv --version           # e.g. uv 0.5.x
node --version         # e.g. v20.x.x
npm --version          # e.g. 10.x.x
docker --version       # Docker version 2x.x
docker compose version # Docker Compose version v2.x
```

> **What is `uv`?** `uv` replaces `pip` + `venv` + `pyenv`. It installs Python 3.11 and project packages 10–50× faster than `pip`.

---

### Step 1: Clone the Repository Inside WSL2 (Important!)

> **Windows Performance Rule:** Always clone inside your WSL2 Linux home directory (`~/projects/`), **NOT** under `/mnt/c/...`. Running Postgres, `uv`, or Vite inside `/mnt/c/` is 5–10× slower and causes file-permission bugs.

```bash
mkdir -p ~/projects && cd ~/projects
git clone https://github.com/TuanAnhBui/ai-workbench.git
cd ai-workbench
git status
```

*(If your Windows devbox already has the repo cloned in WSL2, just `cd` into it and run `git pull origin main`.)*

---

### Step 2: Create the Directory Skeleton & Python Package Markers

Run this from the repo root (`ai-workbench/`):

```bash
mkdir -p infra/searxng contracts fixtures \
  services/workbench-api/src/workbench_api/{auth,db,schemas,middleware,llm,tools,services,routers} \
  services/workbench-api/{scripts,tests} \
  apps/workbench-web

# IMPORTANT: Do NOT pre-create `services/workbench-api/alembic/`!
# On Day 1, `alembic init -t async alembic` will create it automatically (and fails if it already exists).

# Create `__init__.py` files so Python recognizes these folders as importable packages
touch services/workbench-api/src/workbench_api/__init__.py
touch services/workbench-api/src/workbench_api/{auth,db,schemas,middleware,llm,tools,services,routers}/__init__.py
```

#### Step 2B: Install Your Learning Skill Stack in Your Implementation Repo
Because this learning-kit repo keeps skill templates in `templates/skills/` (tracked cleanly in Git), copy them into your implementation repo's local skill folder (`.agents/skills/` for Antigravity/Codex or `.claude/skills/` for Claude Code), and add Matt Pocock's core skills (`grill-me`, `tdd`, `improve-codebase-architecture`):

```bash
# 1. Copy the 2 workbench custom skills into your active agent skills directory
mkdir -p .agents/skills
cp -r templates/skills/workbench-task-runner .agents/skills/
cp -r templates/skills/workbench-adversarial-review .agents/skills/

# 2. (Recommended) Also install Matt Pocock's skills (`grill-me`, `tdd`, `improve-codebase-architecture`)
#    from https://github.com/mattpocock/skills into your agent's skills directory.
```

---

### Step 3: Verify `.gitignore` (Do NOT Overwrite!)
`.gitignore` is already committed in the repo root so large `.epub` books, `.env` secrets, `.venv/`, `node_modules/`, and local `data/` are never pushed to GitHub.

Verify it contains `*.epub` and `.env`:
```bash
cat .gitignore
```

---

### Step 4: Create `.env.example` and Your Local `.env`
- **`.env.example`** is a safe template committed to Git (no real API keys).
- **`.env`** is your private local config (ignored by Git).

Create `.env.example`:
```bash
cat << 'EOF' > .env.example
# Service & Platform Settings
APP_ENV=local
API_PREFIX=/api/v1/workbench
AUTH_MODE=header

# Infrastructure (matches infra/docker-compose.yml)
DATABASE_URL=postgresql+asyncpg://workbench:workbench@localhost:5432/workbench
REDIS_URL=redis://localhost:6379/0

# OpenAI-Compatible LLM Client
# Works with OpenAI, Gemini OpenAI-compat, or local Ollama
LLM_BASE_URL=https://api.openai.com/v1
LLM_API_KEY=your-api-key-here
LLM_FAST_MODEL=gpt-4o-mini
LLM_STRONG_MODEL=gpt-4o
LLM_EMBEDDING_MODEL=text-embedding-3-small

# Self-Hosted Web Search (Day 7: SearXNG in infra/docker-compose.yml — mocked when LLM_MOCK_MODE=true)
SEARCH_PROVIDER=searxng
SEARXNG_URL=http://localhost:8080

# Set true for deterministic, zero-cost automated tests
LLM_MOCK_MODE=true
EOF
```

Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```
*(When you're ready to run live LLM calls in the UI, open `.env` and replace `your-api-key-here` with your real API key, and set `LLM_MOCK_MODE=false`.)*

---

### Step 5: Create `infra/searxng/settings.yml` & `infra/docker-compose.yml`

1. Create `infra/searxng/settings.yml` (SearXNG disables JSON output by default—this enables `/search?q=...&format=json` for our self-hosted `web_search` tool):
```bash
cat << 'EOF' > infra/searxng/settings.yml
use_default_settings: true

server:
  secret_key: "local-dev-searxng-secret-change-in-prod"
  limiter: false

search:
  safe_search: 1
  formats:
    - html
    - json
EOF
```

2. Create `infra/docker-compose.yml` (runs 3 local containers: **Postgres 16 + pgvector**, **Redis 7**, and **SearXNG**):
```bash
cat << 'EOF' > infra/docker-compose.yml
services:
  postgres:
    image: pgvector/pgvector:pg16
    container_name: workbench-postgres
    environment:
      POSTGRES_USER: workbench
      POSTGRES_PASSWORD: workbench
      POSTGRES_DB: workbench
    ports:
      - "5432:5432"
    volumes:
      - workbench_pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U workbench -d workbench"]
      interval: 5s
      timeout: 3s
      retries: 10

  redis:
    image: redis:7-alpine
    container_name: workbench-redis
    ports:
      - "6379:6379"
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - workbench_redisdata:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10

  searxng:
    image: searxng/searxng:latest
    container_name: workbench-searxng
    ports:
      - "8080:8080"
    volumes:
      - ./searxng/settings.yml:/etc/searxng/settings.yml:ro
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- 'http://localhost:8080/healthz' >/dev/null 2>&1 || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 10

volumes:
  workbench_pgdata:
  workbench_redisdata:
EOF
```

---

### Step 6: Create `services/workbench-api/pyproject.toml`
This file defines your Python backend package (`workbench_api`), its dependencies, and `pytest` async settings:

```bash
cat << 'EOF' > services/workbench-api/pyproject.toml
[build-system]
requires = ["setuptools>=68.0"]
build-backend = "setuptools.build_meta"

[project]
name = "workbench-api"
version = "0.1.0"
description = "Enterprise Agentic Workbench FastAPI Service"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.115.0",
    "uvicorn[standard]>=0.32.0",
    "pydantic>=2.9.0",
    "pydantic-settings>=2.6.0",
    "sqlalchemy[asyncio]>=2.0.36",
    "asyncpg>=0.30.0",
    "alembic>=1.14.0",
    "pgvector>=0.3.6",
    "redis>=5.2.0",
    "openai>=1.55.0",
    "httpx>=0.28.0",
    "python-multipart>=0.0.17",
    "pypdf>=5.1.0",
    "jsonschema>=4.23.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.3.0",
    "pytest-asyncio>=0.24.0",
    "ruff>=0.8.0",
]

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
asyncio_mode = "auto"
asyncio_default_fixture_loop_scope = "session"
asyncio_default_test_loop_scope = "session"
testpaths = ["tests"]
EOF
```

---

### Step 7: Create the Root `Makefile`
> **Important for Freshers:** A `Makefile` requires **real TAB characters** (not spaces!) before each command line. Using the `cat << 'EOF' > Makefile` command below preserves tabs automatically so you won't hit a syntax error.

```bash
cat << 'EOF' > Makefile
.PHONY: up down logs install-api install-web migrate test dev-api dev-web openapi

up:
	docker compose -f infra/docker-compose.yml up -d

down:
	docker compose -f infra/docker-compose.yml down

logs:
	docker compose -f infra/docker-compose.yml logs -f

install-api:
	cd services/workbench-api && uv venv --python 3.11 .venv && uv pip install --python .venv/bin/python -e ".[dev]"

install-web:
	cd apps/workbench-web && npm install

migrate:
	cd services/workbench-api && .venv/bin/alembic upgrade head

test:
	cd services/workbench-api && \
	DATABASE_URL=postgresql+asyncpg://workbench:workbench@localhost:5432/workbench_test \
	REDIS_URL=redis://localhost:6379/1 \
	LLM_MOCK_MODE=true \
	.venv/bin/pytest -v

dev-api:
	cd services/workbench-api && .venv/bin/uvicorn workbench_api.main:app --reload --port 8000

dev-web:
	cd apps/workbench-web && npm run dev

openapi:
	cd services/workbench-api && LLM_MOCK_MODE=true .venv/bin/python -c "import json; from workbench_api.main import app; print(json.dumps(app.openapi(), indent=2))" > ../../contracts/openapi.json
EOF
```

---

### Step 8: Boot Docker Infra, Create Python `.venv` with `uv`, & Verify Everything

Run these commands one block at a time:

#### 8.1 Start Postgres, Redis & SearXNG
```bash
make up
docker ps
```
Wait ~10–15 seconds and verify all 3 containers (`workbench-postgres`, `workbench-redis`, `workbench-searxng`) are `Up` / `healthy`.

#### 8.2 Enable `pgvector` & Create Isolated `workbench_test` DB
```bash
# Enable pgvector in your dev DB
docker exec -it workbench-postgres psql -U workbench -d workbench -c "CREATE EXTENSION IF NOT EXISTS vector; SELECT extname, extversion FROM pg_extension WHERE extname='vector';"

# Create a separate DB for `make test` so automated tests never wipe your manual dev data
docker exec -it workbench-postgres psql -U workbench -d workbench -c "CREATE DATABASE workbench_test;"
docker exec -it workbench-postgres psql -U workbench -d workbench_test -c "CREATE EXTENSION IF NOT EXISTS vector;"
```

#### 8.3 Verify Redis & Self-Hosted SearXNG
```bash
docker exec -it workbench-redis redis-cli ping
# Expected: PONG

curl -s "http://localhost:8080/search?q=ibuprofen&format=json" | head -c 300 && echo ""
# Expected: JSON starting with {"query": "ibuprofen", "results": [...]}
```

#### 8.4 Create the Python Virtual Environment (`.venv`) & Install Packages with `uv`
```bash
make install-api
```
> **What just happened?** `uv venv --python 3.11 .venv` created an isolated Python environment at `services/workbench-api/.venv`, and `uv pip install -e ".[dev]"` installed `workbench-api` in **editable mode** (`-e`) plus all dependencies (`fastapi`, `sqlalchemy`, `pgvector`, `redis`, `openai`, `httpx`, `pytest`).
>
> **Tip (Optional):** Whenever you want to run Python commands manually inside `services/workbench-api/`, you can either prefix with `.venv/bin/python` (like the `Makefile` does) or activate the venv in your shell:
> ```bash
> source services/workbench-api/.venv/bin/activate
> # Your prompt will show (.venv); run `deactivate` when done.
> ```

Verify Python imports work cleanly:
```bash
services/workbench-api/.venv/bin/python -c "import fastapi, sqlalchemy, pgvector, redis, openai, httpx, pytest; print('ALL IMPORTS OK')"
```

#### 8.5 Pre-Pull the Sandbox Image (Used on Day 16)
```bash
docker pull python:3.11-slim
```

#### 8.6 Commit & Push Your Day 0 Setup
```bash
git add .
git status
git commit -m "day-00: platform-ready repo structure, docker infra, and uv venv setup"
git push origin main
```

---

## 4. Day 0 Readiness Checklist (Before Starting Day 1)
- [ ] `git status` is clean on `main` and pushed to `origin` (`.env` and `.venv/` are NOT tracked).
- [ ] `docker ps` shows `workbench-postgres`, `workbench-redis`, and `workbench-searxng` running cleanly.
- [ ] `workbench` and `workbench_test` DBs both have the `vector` extension enabled.
- [ ] `redis-cli ping` returns `PONG` and SearXNG `/search?q=ibuprofen&format=json` returns JSON.
- [ ] `services/workbench-api/.venv/bin/python -c "import fastapi, sqlalchemy, pgvector, redis, openai, httpx, pytest; print('ALL IMPORTS OK')"` prints `ALL IMPORTS OK`.
- [ ] `python:3.11-slim` Docker image is pulled locally.
- [ ] You've opened `docs/plan/day-01/guide.md` and completed **Task T1** (synthetic fixtures + **My Design Decisions**) before triggering **Task T2** in `docs/plan/day-01/agent-tasks.md`!

---

## 5. Common Windows / WSL2 Troubleshooting (Quick Fixes)
- **`docker: command not found` or `Cannot connect to the Docker daemon` inside WSL2:** Open **Docker Desktop for Windows** → **Settings → Resources → WSL Integration** → enable **Ubuntu** → **Apply & Restart**.
- **`port is already allocated` (5432, 6379, or 8080):** Another Windows or WSL service is using that port. Check in PowerShell with `netstat -ano | findstr :5432` or change the host port in `infra/docker-compose.yml` + `.env`.
- **`Makefile: *** missing separator. Stop.`:** Spaces were pasted instead of a TAB in `Makefile`. Re-run Step 7's `cat << 'EOF' > Makefile` command.
- **`uv: command not found` after installing `uv`:** Run `source ~/.local/bin/env` (or close and reopen your Ubuntu WSL2 terminal) so `PATH` reloads.
- **Slow `uv` / `npm` / Docker mounts:** Make sure your repo is cloned under `~/projects/ai-workbench` inside WSL2, **not** `/mnt/c/...`.
