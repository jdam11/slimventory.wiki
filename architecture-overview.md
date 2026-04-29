# Architecture Overview

SLIM is a three-tier application deployed as a Docker Compose stack.

## Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18, TypeScript, Vite, Ant Design v5, TanStack Query |
| Backend | FastAPI, SQLAlchemy 2, Pydantic v2, Alembic |
| Database | MySQL 8 (utf8mb4) |
| Automation Sidecar | FastAPI + `ansible-playbook` runner container |
| Auth | Argon2 password hashing, JWT (HS256), httpOnly cookies |
| Runtime | Docker Compose (Nginx + Uvicorn + MySQL + ansible-runner) |

## Services

```
┌─────────────────────────────────────────┐
│              Docker Compose             │
│                                         │
│  ┌───────────┐   /api   ┌───────────┐  │
│  │  frontend  │────────▶│  backend   │  │
│  │  (nginx)   │         │ (uvicorn)  │  │
│  │ :8080→3000 │         │   :8000    │  │
│  └───────────┘         └─────┬──────┘  │
│                               │         │
│                ┌──────────────▼──────┐ │
│                │   ansible-runner    │ │
│                │ FastAPI sidecar for │ │
│                │ playbook execution  │ │
│                └──────────────┬──────┘ │
│                               │        │
│                         ┌─────▼──────┐ │
│                         │     db     │ │
│                         │  (mysql)   │ │
│                         │   :3306    │ │
│                         └───────────┘ │
└─────────────────────────────────────────┘
```

### Frontend (Nginx)

- Serves the Vite-built React SPA on container port 8080 (mapped to host port 3000)
- Reverse-proxies `/api` requests to the backend on port 8000
- Applies security headers (CSP, HSTS, X-Frame-Options, etc.)

### Backend (Uvicorn)

- FastAPI application served by Uvicorn on port 8000
- Handles authentication, business logic, and database access
- Runs Alembic migrations on startup
- Manages Proxmox sync scheduling via APScheduler
- Manages backup scheduling via APScheduler
- Coordinates automation runs, templates, vault credentials, and Git repo workflows

### Ansible Runner Sidecar

- Exposes only the internal Docker network port used by the backend
- Executes `ansible-playbook` from synced repositories and temporary inventory files
- Shares only the repo and known-hosts volumes with the backend
- Must not be published directly to the host or internet
- Queries Prometheus and Loki APIs for monitoring summaries, derived alerts, and recent homelab logs
- Hosts the AI Ops APIs, provider discovery, agent/tool management, conversation storage, prompt assist, and zero-trust context layer

### Automation Sidecar (`ansible-runner`)

- Runs a small FastAPI service dedicated to `ansible-playbook` execution
- Receives execution requests from the backend over the internal Docker network
- Streams run output back to the backend
- Keeps execution tooling isolated from the main application container

### Database (MySQL)

- MySQL 8.0 with `utf8mb4` character set
- Schema initialized from `db/schema.sql` on first run
- User grants applied from `db/02_grants.sh`
- Data persisted in a Docker volume (`mysql_data`)

## Request flow

1. Browser sends request to Nginx on port 3000
2. Static assets are served directly by Nginx
3. API requests (`/api/*`) are proxied to Uvicorn on port 8000
4. FastAPI validates authentication (JWT or cookie)
5. Request is routed to the appropriate handler
6. SQLAlchemy queries MySQL and returns data
7. Pydantic serializes the response
8. Response flows back through Nginx to the browser

For automation runs:

1. Backend resolves the playbook, inventory targeting, and optional vault credential
2. Backend sends the execution request to the `ansible-runner` sidecar
3. The sidecar runs `ansible-playbook` and captures output
4. The backend exposes that output through the automation run APIs and SSE stream

For monitoring:

1. Frontend requests `/api/monitoring/overview` or `/api/monitoring/logs`
2. Backend issues read-only API calls to the configured Prometheus and Loki endpoints
3. Backend normalizes target health, node pressure, and recent log lines into UI-friendly responses
4. Frontend renders the Monitoring page and home-dashboard monitoring summary cards

For AI Ops chat:

1. Frontend posts a chat request to `/api/ai/chat/stream`
2. Backend verifies the global `Agentic NOC / IT` setting and admin access
3. Backend loads the manager agent, conversation history, selected provider, and safe page context
4. Backend builds a sanitized read-only context payload with no secrets or secret-bearing fields
5. The manager either answers directly or routes the turn to exactly one specialist
6. The specialist receives the same safe context plus only the AI tools assigned to that agent
7. If the specialist emits a valid `run_ai_tool` action and the user explicitly asked to execute something, the backend validates the tool assignment and triggers the linked job template run path
8. The response streams back to the browser over SSE and the conversation may be auto-titled after the first reply

## Background processes

- **Proxmox sync scheduler** — APScheduler runs in the backend process and triggers syncs on a configurable cron schedule
- **Backup scheduler** — APScheduler also manages encrypted backup jobs and retention refreshes
- **Sync locking** — prevents concurrent syncs from running simultaneously
- **Job template scheduler** — persisted job template schedules are restored at startup
- **Automation run orchestration** — the backend tracks run state while the sidecar performs playbook execution
- **AI conversations** — provider-backed streaming chat with admin-scoped message persistence, manager routing, and one bounded AI execution path through assigned AI tools
