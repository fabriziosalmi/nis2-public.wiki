# Architecture

## Component Overview

```
Browser
  |
  v
Caddy  (reverse proxy, automatic TLS)
  |
  +---> Next.js 15  (frontend, port 8077)
  |       React, shadcn/ui, Tailwind CSS
  |
  +---> FastAPI  (API, port 8000)
          |
          +---> PostgreSQL  (persistent storage, port 5432)
          |       Row-Level Security per organisation
          |
          +---> Redis  (cache, sessions, Celery broker)
          |       Databases 0 (sessions), 1 (broker), 2 (results)
          |
          +---> Celery Worker  (scan execution, report generation)
          |       asyncio + aiohttp + dnspython + playwright
          |
          +---> Celery Beat  (scheduled scan dispatch, deadline alerts)
```

---

## Monorepo Structure

| Path | Technology | Purpose |
|---|---|---|
| `packages/scanner` | Python 3.12, aiohttp, asyncio, dnspython, playwright | Scanner engine and NIS2 compliance checks |
| `packages/api` | FastAPI, Pydantic v2, SQLAlchemy 2 (async), Alembic, Celery | REST API, authentication, task definitions, migrations |
| `packages/web` | Next.js 15, React 19, shadcn/ui, Tailwind CSS, NextAuth | Frontend dashboard |
| `infra/docker` | Docker Compose, Caddy | Development and production orchestration |
| `scripts/` | Python | Database seeding and migration helpers |
| `docs/` | VitePress | Documentation source |

---

## Data Flow

### Manual scan

1. User creates a scan via the dashboard or `POST /api/v1/scans`.
2. The API validates the request, creates a `scans` row in PostgreSQL with status `pending`, and dispatches a Celery task.
3. The Celery worker picks up the task. For each target asset, it invokes the scanner engine.
4. The scanner runs checks in parallel using `asyncio`. HTTP requests use `aiohttp`. DNS lookups use `dnspython` in a thread executor. Legal page analysis uses a headless Chromium instance via `playwright`.
5. Results pass through the compliance engine, which maps each finding to NIS2 Art. 21 sub-paragraphs and calculates severity.
6. Findings are written to the `findings` table. The `compliance_matrix` JSON field on the `scans` row is populated. Scan status is set to `completed`.
7. The frontend polls `GET /api/v1/scans/{scan_id}` and renders results when status reaches `completed`.

### Scheduled scans

1. An admin or auditor creates a schedule with a cron expression via the dashboard or `POST /api/v1/scan-schedules`.
2. Celery Beat evaluates cron expressions against the current wall-clock time and dispatches scan tasks at the configured cadence.
3. Execution is identical to a manual scan from step 3 onwards.

### Report generation

1. User requests `POST /api/v1/reports/generate` with a scan ID and format.
2. A Celery task generates the file in the requested format (PDF, JSON, CSV, HTML, or JUnit XML).
3. The file is written to the `reports-data` Docker volume shared between the worker and API containers.
4. The task result (file path and metadata) is stored in Redis as a Celery result.
5. The user polls `GET /api/v1/reports/status/{task_id}` and downloads via `GET /api/v1/reports/download/{task_id}`.

### Art. 23 deadline alerts

1. Celery Beat runs a deadline check task every 15 minutes.
2. For each open incident, it computes the time remaining until the 24 h, 72 h, and 1-month CSIRT thresholds.
3. When a threshold is within 2 hours or has just passed, an alert is dispatched to all configured notification channels (email, webhook, Slack).
4. A Redis key prevents duplicate alerts for the same incident and threshold within a deduplification window.

---

## Database Schema

| Table | Description |
|---|---|
| `users` | User accounts — email, bcrypt password hash, full name, active flag, `password_changed_at`, TOTP fields |
| `organizations` | Tenant organisations — name, slug |
| `memberships` | User-organisation pairs with role (`admin`, `auditor`, `viewer`) |
| `assets` | Scan targets — name, target type, target value, tags, pinned IP |
| `scans` | Scan runs — status, config snapshot, start/end timestamps, compliance matrix, scores |
| `scan_results` | Raw per-target output per scan |
| `findings` | Individual check results — severity, NIS2 article, category, status, remediation |
| `scan_schedules` | Cron-based schedules — expression, config snapshot, active flag |
| `api_keys` | Long-lived API keys — bcrypt hash of the raw key, scopes, last used |
| `notification_channels` | Notification channel configuration per organisation (email, webhook, Slack) |
| `audit_logs` | Per-request audit trail — action, resource type, resource ID, IP, user agent |
| `password_reset_tokens` | Single-use reset tokens — SHA-256 hash, expiry, `used_at` timestamp |
| `revoked_tokens` | Revoked refresh token JTIs for the single-use rotation chain |
| `vendors` | Vendor inventory — name, criticality, scoring fields, ACN relevance |
| `business_processes` | BIA process inventory — RTO, RPO, MTPD, impact dimensions |
| `incidents` | Incident records — taxonomy, timeline, CSIRT deadline tracking |

### Multi-tenancy and Row-Level Security

Every user-facing table except `users`, `organizations`, `memberships`, and auth-related tables carries an `organization_id` column. PostgreSQL Row-Level Security (RLS) enforces isolation at the database layer:

- Migration `002_add_rls_policies` enables RLS and creates a `tenant_isolation` policy on all tenant-scoped tables.
- Every request sets `app.current_org_id` as a PostgreSQL session-local variable before executing queries.
- The RLS policy predicate: `organization_id::text = current_setting('app.current_org_id', true) OR current_setting('app.bypass_rls', true) = 'on'`
- The `app.bypass_rls = 'on'` path is used only for bootstrap operations (user creation, org creation) within the same transaction, then cleared automatically when the transaction ends.

The application database role must be `NOSUPERUSER NOBYPASSRLS`. Superuser roles bypass RLS unconditionally even when `FORCE ROW LEVEL SECURITY` is set. If the application connects as a superuser, the API logs a warning and in `ENVIRONMENT=production` refuses to start.

---

## Authentication Model

### Session-based (web)

1. `POST /auth/login` sets three httpOnly cookies: `access_token`, `refresh_token`, `csrf_token`.
2. State-changing requests must echo `csrf_token` as the `X-CSRF-Token` header (double-submit CSRF protection).
3. `POST /auth/refresh` issues a new access token and rotates the refresh token. Refresh tokens are single-use; reusing a spent token revokes the entire token family (jti chain tracking in `revoked_tokens`).

### Bearer token (API / SDK)

The JWT from any login response can also be passed as `Authorization: Bearer <token>`. No cookie is required.

### API key

Long-lived keys prefixed `nis2_` are accepted on read endpoints without a cookie. Keys carry explicit scopes (`finding:read`, `asset:read`, `scan:read`, etc.) and are validated against the endpoint's required scope on every request.

### TOTP MFA

After password validation, if the user has TOTP enabled, the login flow requires an additional `POST /auth/totp/verify` with a valid 6-digit TOTP code before issuing tokens. TOTP secrets are stored encrypted in the `users` table.

### RS256 support

When `JWT_ALGORITHM=RS256`, tokens are signed with the RSA private key and can be verified by third-party systems using the public key published at `GET /.well-known/jwks.json` in standard JWKS format.

---

## Security Controls Summary

| Control | Implementation |
|---|---|
| Tenant isolation | PostgreSQL RLS (`tenant_isolation` policy, `FORCE ROW LEVEL SECURITY`) |
| Authentication | JWT (HS256 or RS256), httpOnly cookies, CSRF double-submit |
| Multi-factor authentication | TOTP (RFC 6238) per user |
| Session integrity | Refresh token rotation with family revocation |
| Password security | bcrypt hashing, `password_changed_at` watermark for cross-session invalidation |
| Rate limiting | SlowAPI on all auth and sensitive endpoints |
| Audit trail | Per-request `audit_logs` with action, resource, IP, and user agent |
| Content security | Content-Security-Policy, X-Frame-Options, HSTS (via Caddy) |
| API key scopes | Endpoint-level scope enforcement via `dual_auth_with_scope()` |
| Secret detection | gitleaks on full git history in CI |
| Dependency audit | pip-audit (Python) and npm audit (Node.js) in CI |
