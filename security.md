# Security

SLIM implements multiple layers of security for authentication, data protection, and network hardening.

## Authentication

- **Password hashing:** Argon2 (with automatic upgrade from legacy PBKDF2)
- **JWT tokens:** HS256 algorithm, configurable expiry
- **Cookies:** httpOnly, SameSite=lax, Secure flag when behind HTTPS
- **Rate limiting:** Login endpoints limited to 5 requests/minute per IP
- **Password policy:** Minimum 8 characters with uppercase, lowercase, and digit

## Access control

| Area | Admin | Readonly |
|------|-------|----------|
| Inventory, monitoring, playbook discovery, job templates, run history | Read/write where applicable | Read-only |
| Vault credentials and backups | Full access | No access |
| AI Ops providers, settings, agents, tools, conversations, and chat | Full access | No access |
| Mutating API routes | Allowed | `403 Forbidden` |

Write operations are protected by the `require_admin` dependency on mutating endpoints and all AI Ops routes.

## Security headers

All API responses include:

| Header | Value |
|--------|-------|
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `DENY` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `X-Permitted-Cross-Domain-Policies` | `none` |
| `Cache-Control` | `no-store` |
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains` (HTTPS only) |
| `Content-Security-Policy` | Strict policy via Nginx |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation()` |

## Data encryption

| Data | Method |
|------|--------|
| User passwords | Argon2 hash (irreversible) |
| Proxmox credentials | Fernet symmetric encryption |
| Vault credentials | Fernet-wrapped secret fields |
| Secret field values | Fernet symmetric encryption |
| AI provider API keys | Fernet symmetric encryption |
| Database backups | Fernet symmetric encryption (HKDF-derived key) |
| Other data | Plaintext |

## Zero-trust AI Ops

The AI Ops workspace is treated as untrusted text generation infrastructure, not as an internal app principal.

- It does not receive direct database or ORM access.
- It does not call generic internal APIs.
- It only receives a server-built allowlisted context payload.
- Secret-bearing records and fields are excluded before prompts are built.
- It cannot add repos, sync repos, edit hosts, manage credentials, or perform unrestricted writes.
- All AI routes are admin-only and also require the global `Agentic NOC / IT` feature flag for chat.
- The Manager agent may only answer directly or delegate to exactly one enabled specialist.
- Specialists only see the tools assigned to them by the backend.
- The only allowed AI-triggered write is running one enabled AI tool that maps to an existing job template and only when the user explicitly asked to execute something.
- Prompt assist and AI-tool prefill use sanitized SLIM lab context, not raw secrets or unrestricted live system access.

This means AI safety is enforced in backend code, not by prompt text alone.

## Network protections

- **CORS:** configurable allowed origins, credentials enabled
- **Trusted proxies:** `X-Real-IP` only honored from configured CIDRs
- **SSRF protection:** Proxmox URLs block loopback, link-local, and reserved addresses
- **Inventory token:** constant-time comparison to prevent timing attacks

## Input validation

- All request bodies validated through Pydantic schemas
- Query parameters bounded (`limit` max 1000, `skip` min 0)
- String fields sanitized by Pydantic type coercion

## Production checklist

- [ ] Set strong, unique `SECRET_KEY`, `DB_PASSWORD`, `MYSQL_ROOT_PASSWORD`
- [ ] Change default `ADMIN_PASSWORD` and `READONLY_PASSWORD`
- [ ] Set `SECURE_COOKIES=true` behind an HTTPS reverse proxy
- [ ] Set a dedicated `PROXMOX_ENCRYPTION_KEY`
- [ ] Review `CORS_ORIGINS` — remove localhost entries
- [ ] Review `TRUSTED_PROXIES` — restrict to your actual proxy IPs
- [ ] Generate an `ANSIBLE_INVENTORY_TOKEN` for script access
- [ ] Keep the `ansible-runner` sidecar on the internal Docker network only
- [ ] Keep `LOG_LEVEL=INFO` or higher (DEBUG exposes API docs)
- [ ] Review AI provider access and enable only the providers you actually use
- [ ] Review enabled agents, system prompts, and AI tools before turning on `Agentic NOC / IT`
