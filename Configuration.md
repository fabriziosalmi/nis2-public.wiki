# Configuration

All configuration is managed through environment variables in `.env`. Copy `.env.example` to `.env` before first run. Variables marked **required in production** have no safe default and must be set explicitly when `ENVIRONMENT=production`.

---

## Application Environment

| Variable | Default | Description |
|---|---|---|
| `ENVIRONMENT` | `development` | Set to `production` to enforce JWT validation, strict CORS, RLS startup checks, and disable the dev email outbox |

---

## Database

| Variable | Default | Description |
|---|---|---|
| `DATABASE_URL` | `postgresql+asyncpg://nis2:nis2secret@postgres:5432/nis2` | Async connection string used by FastAPI and SQLAlchemy |
| `DATABASE_URL_SYNC` | `postgresql://nis2:nis2secret@postgres:5432/nis2` | Synchronous connection string used by Alembic for migrations |
| `POSTGRES_USER` | `nis2` | PostgreSQL user created by the `postgres` Docker service |
| `POSTGRES_PASSWORD` | `nis2secret` | **Required in production** — change to a strong random value |
| `POSTGRES_DB` | `nis2` | PostgreSQL database name |

---

## Redis

| Variable | Default | Description |
|---|---|---|
| `REDIS_URL` | `redis://redis:6379/0` | Redis connection for caching and sessions |

---

## Authentication (JWT)

| Variable | Default | Description |
|---|---|---|
| `JWT_SECRET` | — | **Required** — secret key for signing JWT tokens. Generate with `openssl rand -hex 32`. Must be at least 32 characters |
| `JWT_ALGORITHM` | `HS256` | Signing algorithm. Supports `HS256` and `RS256`. RS256 requires `JWT_PRIVATE_KEY` and `JWT_PUBLIC_KEY` |
| `JWT_PRIVATE_KEY` | — | PEM-encoded RSA private key, required when `JWT_ALGORITHM=RS256` |
| `JWT_PUBLIC_KEY` | — | PEM-encoded RSA public key, required when `JWT_ALGORITHM=RS256`. Exposed at `GET /.well-known/jwks.json` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | Access token lifetime in minutes |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `7` | Refresh token lifetime in days. Refresh tokens are single-use and rotation-tracked |

### RS256 key generation

```bash
openssl genpkey -algorithm RSA -out private_key.pem -pkeyopt rsa_keygen_bits:2048
openssl rsa -pubout -in private_key.pem -out public_key.pem
```

Set `JWT_PRIVATE_KEY` and `JWT_PUBLIC_KEY` to the contents of those files (newlines escaped as `\n`, or use multi-line block syntax in `.env`).

---

## Password Reset

| Variable | Default | Description |
|---|---|---|
| `PUBLIC_URL` | `http://localhost:8077` | Base URL included in reset-link emails: `${PUBLIC_URL}/reset-password?token=…` |
| `RESET_TOKEN_TTL_MINUTES` | `30` | Token lifetime in minutes. Tokens are single-use; once consumed they are rejected even within the TTL |
| `SMTP_HOST` | `` (dev outbox) | SMTP relay hostname. Leave empty in development — emails are captured in-process and accessible at `GET /api/v1/auth/debug/last-email` (non-production only) |
| `SMTP_PORT` | `587` | SMTP port |
| `SMTP_USER` | — | SMTP authentication username |
| `SMTP_PASSWORD` | — | SMTP authentication password |
| `SMTP_FROM` | `noreply@nis2.local` | `From:` address on outgoing emails |
| `SMTP_STARTTLS` | `true` | Issue `STARTTLS` after `EHLO` (standard for ports 25/587) |
| `SMTP_SSL` | `false` | Wrap the connection in TLS from the start (port 465). Mutually exclusive with `SMTP_STARTTLS` |

---

## Celery (Task Queue)

| Variable | Default | Description |
|---|---|---|
| `CELERY_BROKER_URL` | `redis://redis:6379/1` | Celery message broker (Redis database 1) |
| `CELERY_RESULT_BACKEND` | `redis://redis:6379/2` | Celery result storage (Redis database 2) |
| `CELERY_WORKER` | — | Set to `1` in the worker Docker service. Switches SQLAlchemy to NullPool to avoid event-loop conflicts across tasks |

---

## Reports

| Variable | Default | Description |
|---|---|---|
| `REPORT_TTL_DAYS` | `30` | Days to retain generated report files. A daily Celery Beat task removes files older than this threshold from the shared `reports-data` volume |

Generated reports (PDF, JSON, CSV, HTML, JUnit XML) are written to `/tmp/nis2-reports/` on the Celery worker, shared with the API container via the `reports-data` Docker named volume.

---

## Frontend (Next.js)

| Variable | Default | Description |
|---|---|---|
| `NEXTAUTH_URL` | `http://localhost:8077` | NextAuth base URL. Set to your public HTTPS URL in production |
| `NEXTAUTH_SECRET` | — | **Required** — NextAuth session encryption secret. Generate with `openssl rand -hex 32` |
| `API_URL` | `http://localhost:8000` | Internal API URL used by Next.js server-side rendering |
| `NEXT_PUBLIC_API_URL` | `http://localhost:8000` | Public API URL used by the browser. Set to your public HTTPS URL in production |

---

## Caddy (Reverse Proxy)

| Variable | Default | Description |
|---|---|---|
| `DOMAIN` | `nis2.yourdomain.com` | Domain for Caddy auto-HTTPS. Caddy requests a Let's Encrypt certificate for this domain on first start |

---

## Row-Level Security

| Variable | Default | Description |
|---|---|---|
| `RLS_SUPERUSER_OK` | — | Set to `1` to suppress the startup error when the database role is `SUPERUSER` or `BYPASSRLS`. Not recommended for production — provision a non-superuser app role instead |

---

## Scanner Defaults

Scanner behaviour is configurable per scan or per organisation. Org-level defaults are stored in the `organizations` table and are editable from **Settings** in the dashboard.

| Parameter | Default | Description |
|---|---|---|
| `scan_timeout` | `10` (seconds) | Per-check network timeout |
| `concurrency` | `20` | Maximum parallel tasks within a single scan |
| `max_hosts` | `0` (unlimited) | Maximum number of hosts to probe per scan |
| `dns_checks` | `true` | Enable DNS security checks |
| `web_checks` | `true` | Enable HTTP header and TLS checks |
| `port_scan` | `true` | Enable TCP port scanning |
| `whois_checks` | `true` | Enable WHOIS lookups |

These are set at scan creation time via the API body or the dashboard form. Organisation defaults are used when a parameter is not explicitly provided.
