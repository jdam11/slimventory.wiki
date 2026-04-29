# Project Structure

```
.
├── ansible-runner/              # FastAPI sidecar that executes ansible-playbook runs
│   ├── main.py                  # Sidecar API entrypoint
│   ├── requirements.txt         # Sidecar Python dependencies
│   └── Dockerfile
├── backend/                     # FastAPI application
│   ├── app/
│   │   ├── models/
│   │   │   ├── auth.py          # AppUser, UserRole models
│   │   │   ├── ai.py            # AI providers, agents, tools, conversations
│   │   │   ├── inventory.py     # Core inventory ORM models
│   │   │   ├── git.py           # Git repos, playbooks, and automation runs
│   │   │   └── job_templates.py # Job templates, schedules, and vault credentials
│   │   ├── routers/
│   │   │   ├── ai.py            # AI Ops provider, agent, tool, conversation, and chat APIs
│   │   │   ├── auth.py          # Login, logout, user management
│   │   │   ├── admin.py         # Runtime log level control
│   │   │   ├── hosts.py         # Host CRUD + recycle
│   │   │   ├── inventory.py     # Inventory list, CSV export, Ansible output
│   │   │   ├── proxmox.py       # Proxmox credentials, sync, pending hosts
│   │   │   ├── monitoring.py    # Prometheus/Loki overview, alerts, and logs endpoints
│   │   │   ├── git_repos.py     # Git repo sync and app import endpoints
│   │   │   ├── playbook_runs.py # Automation run execution and history
│   │   │   ├── job_templates.py # Saved automation definitions and schedules
│   │   │   ├── vault_credentials.py # Vault password storage endpoints
│   │   │   └── _factory.py      # Generic CRUD router factory
│   │   ├── schemas/             # Pydantic request/response schemas
│   │   ├── services/
│   │   │   ├── ai.py            # Zero-trust context building, agent routing, prompt assist, and tool execution
│   │   │   ├── proxmox.py       # Proxmox sync client, scheduler, pending queue
│   │   │   ├── monitoring.py    # Prometheus and Loki query helpers
│   │   │   ├── git_service.py   # Git sync and playbook discovery
│   │   │   ├── inventory_builder.py # Inventory filter resolution for automation runs
│   │   │   ├── playbook_execution.py # Shared automation run orchestration
│   │   │   ├── scheduler.py     # Job template scheduling
│   │   │   └── vault_service.py # Temporary vault password file handling
│   │   ├── config.py            # Environment variable validation
│   │   ├── deps.py              # Auth dependencies (get_current_user, require_admin)
│   │   ├── main.py              # FastAPI app, middleware, router registration
│   │   └── security.py          # JWT, Argon2, Fernet encryption
│   ├── alembic/                 # Database migrations
│   │   └── versions/            # Migration files
│   ├── tests/                   # pytest test suite
│   ├── seed.py                  # Sample data seeder
│   ├── Dockerfile
│   └── pyproject.toml
├── frontend/                    # React SPA
│   ├── src/
│   │   ├── api/
│   │   │   ├── ai.ts            # AI Ops providers, agents, tools, chat, and prompt assist API calls
│   │   │   ├── client.ts        # Axios instance with auth handling
│   │   │   ├── crud.ts          # Generic CRUD API functions
│   │   │   ├── auth.ts          # Auth API calls
│   │   │   ├── proxmox.ts       # Proxmox API calls
│   │   │   ├── monitoring.ts    # Monitoring API calls
│   │   │   ├── git.ts           # Git repos and automation runs API calls
│   │   │   ├── job_templates.ts # Job template and vault credential API calls
│   │   │   └── admin.ts         # Admin API calls
│   │   ├── components/
│   │   │   ├── AssistantPanel.tsx # Shared AI Ops popup/page UI with tabs for agents, tools, providers, and settings
│   │   │   ├── CrudPage.tsx     # Reusable CRUD table + modal component
│   │   │   ├── Layout.tsx       # App shell with nested sidebar navigation
│   │   │   ├── InventoryTargetSelector.tsx # Shared automation targeting control
│   │   │   ├── BulkAppImportModal.tsx # Bulk app import workflow
│   │   │   └── PrivateRoute.tsx # Auth-protected route wrapper
│   │   ├── pages/
│   │   │   ├── AssistantPage.tsx # Dedicated admin-only AI Ops route
│   │   │   ├── LoginPage.tsx    # Login form
│   │   │   ├── HomeDashboardPage.tsx # Operational landing page
│   │   │   ├── MonitoringPage.tsx # Monitoring overview, alerts, capacity, services, and logs
│   │   │   ├── DashboardPage.tsx # Inventory overview implementation
│   │   │   ├── InventoryOverviewPage.tsx # Route wrapper for the inventory dashboard
│   │   │   ├── ProxmoxPage.tsx  # Proxmox management
│   │   │   ├── GitReposPage.tsx # Git repository management
│   │   │   ├── JobTemplatesPage.tsx # Automation templates page
│   │   │   ├── PlaybookRunsPage.tsx # Automation run history
│   │   │   ├── VaultCredentialsPage.tsx # Vault credential management
│   │   │   └── tables/          # CRUD table pages (12+ files)
│   │   ├── store/
│   │   │   ├── AuthContext.tsx   # Auth state provider
│   │   │   └── ThemeContext.tsx  # Theme state provider
│   │   ├── theme/               # Ant Design v5 theme configuration
│   │   └── types/
│   │       └── index.ts         # TypeScript interfaces
│   ├── nginx.conf               # Nginx config with security headers
│   └── Dockerfile
├── db/
│   ├── schema.sql               # Initial database schema + views
│   └── 02_grants.sh             # MySQL user grants
├── docker-compose.yml           # Service definitions (build from source)
├── docker-compose.release.yml   # Service definitions (pre-built Docker Hub images)
├── docker-compose.public.yml    # Caddy HTTPS overlay
├── docker-compose.traefik.yml   # Traefik HTTPS overlay
├── Makefile                     # Dev and release commands
├── .env.example                 # Configuration template
├── CLAUDE.md                    # Agent guidance for Claude Code and related agents
├── LICENSE                      # AGPLv3
└── README.md
```

## Key patterns

- **Router factory** — most CRUD routers are generated from a factory function, reducing boilerplate
- **CrudPage component** — the frontend uses a single generic component for all CRUD table views
- **Pydantic schemas** — every request and response has a typed schema for validation
- **SQLAlchemy 2** — async-compatible ORM with declarative models
- **TanStack Query** — frontend uses React Query for server state management
- **Bounded AI execution** — AI tools always wrap existing job templates and are assigned to specific specialist agents
