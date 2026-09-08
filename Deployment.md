# Deployment

## Development vs. Production

The repository ships two Docker Compose files:

| File | Purpose |
|---|---|
| `infra/docker/docker-compose.dev.yml` | Local development. No TLS, mounts source code for hot reload, activates the in-memory email outbox |
| `infra/docker/docker-compose.prod.yml` | Production. Caddy reverse proxy with automatic TLS from Let's Encrypt, no source mounts, environment set to `production` |

`make dev` and `make prod` are aliases for the respective `docker compose up` invocations.

---

## Production Deployment

### Prerequisites

- A server running Linux with Docker Engine 24+ and Docker Compose v2
- Ports 80 and 443 open in the firewall
- A domain name (e.g. `nis2.example.com`) with its A record pointing to the server's public IP
- `git` available on the server

### Steps

**1. Clone and configure**

```bash
git clone https://github.com/fabriziosalmi/nis2-public.git
cd nis2-public
cp .env.example .env
```

**2. Edit `.env` for production**

At minimum, set the following:

```bash
# Domain — Caddy uses this for certificate issuance
DOMAIN=nis2.example.com

# Generate strong secrets (run these commands and paste the output)
JWT_SECRET=$(openssl rand -base64 32)
DATA_ENCRYPTION_KEY=$(openssl rand -base64 32)
NIS2_APP_PASSWORD=$(openssl rand -base64 24)

# PostgreSQL credentials
POSTGRES_PASSWORD=<strong-random-password>
# TWO identities. Tenant isolation rests on Postgres row-level security, and
# Postgres bypasses RLS unconditionally for SUPERUSER/BYPASSRLS roles, so the
# application connects as a plain role and something else owns the schema.
# The API refuses to serve in production if its runtime role is privileged.
DATABASE_URL=postgresql+asyncpg://nis2_app:<strong-random-password>@postgres:5432/nis2
MIGRATION_DATABASE_URL=postgresql+asyncpg://nis2:<strong-random-password>@postgres:5432/nis2

# Where the browser reaches the API
NEXT_PUBLIC_API_URL=https://nis2.example.com/api

# Set environment to production — enables JWT validation, CORS enforcement, RLS checks
ENVIRONMENT=production
```

For SMTP (password reset emails):

```bash
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=noreply@example.com
SMTP_PASSWORD=<smtp-password>
SMTP_FROM=noreply@example.com
SMTP_STARTTLS=true
```

**3. Run database migrations**

```bash
cd packages/api
alembic upgrade head
cd ../..
```

**4. Start the production stack**

```bash
make prod
```

Caddy automatically obtains and renews TLS certificates from Let's Encrypt. The first request on port 80 triggers the ACME challenge — ensure port 80 is reachable and not blocked by a firewall rule before starting.

---

## Caddy Reverse Proxy

Caddy routes incoming requests as follows:

| Path | Destination |
|---|---|
| `/api/*` | FastAPI backend (port 8000) |
| `/docs`, `/redoc` | FastAPI OpenAPI documentation |
| `/.well-known/jwks.json` | JWKS endpoint (FastAPI) |
| `/.well-known/security.txt` | Security contact file (FastAPI) |
| Everything else | Next.js frontend (port 8077) |

TLS certificate management is fully automatic. Caddy stores certificates in a Docker volume (`caddy-data`) that persists across restarts and upgrades.

The `Caddyfile` is at `infra/docker/Caddyfile`. Edit it to add custom headers, access rules, or additional routes.

---

## Database Operations

### Running migrations

Migrations are managed with Alembic. Always run migrations before starting a new version of the API:

```bash
# Apply all pending migrations
docker compose -f infra/docker/docker-compose.prod.yml exec api alembic upgrade head

# Check current revision
docker compose -f infra/docker/docker-compose.prod.yml exec api alembic current

# Show migration history
docker compose -f infra/docker/docker-compose.prod.yml exec api alembic history
```

### Backup

```bash
# Dump the database to a file
docker compose -f infra/docker/docker-compose.prod.yml exec postgres \
  pg_dump -U nis2 nis2 > backup_$(date +%Y%m%d_%H%M%S).sql

# Restore from a dump
cat backup_20260101_120000.sql | \
  docker compose -f infra/docker/docker-compose.prod.yml exec -T postgres \
    psql -U nis2 nis2
```

Automate backups with a cron job on the host:

```cron
0 2 * * * /opt/nis2/scripts/backup.sh >> /var/log/nis2-backup.log 2>&1
```

### Row-Level Security

The production database enforces PostgreSQL Row-Level Security (RLS) on all tenant-scoped tables. Migration `002_add_rls_policies` creates the `tenant_isolation` policy. The API application role must be `NOSUPERUSER NOBYPASSRLS` — if it is not, the API logs a warning at startup and in `ENVIRONMENT=production` refuses to start unless `RLS_SUPERUSER_OK=1` is set.

To verify:

```sql
SELECT rolsuper, rolbypassrls FROM pg_roles WHERE rolname = 'nis2';
-- Both columns should be false
```

---

## Scaling Celery Workers

Scale the Celery worker service to handle more concurrent scans:

```bash
docker compose -f infra/docker/docker-compose.prod.yml up -d --scale worker=4
```

Each worker consumes approximately 200–400 MB of RAM depending on scan concurrency. The default concurrency per worker is controlled by `CELERY_WORKER_CONCURRENCY` (default: number of CPU cores).

---

## Upgrading

```bash
git pull
make prod-down
make prod          # rebuilds images and restarts services
# Then apply any new migrations:
docker compose -f infra/docker/docker-compose.prod.yml exec api alembic upgrade head
```

Consult `CHANGELOG.md` before upgrading — breaking changes and required migration steps are noted there.

---

## Monitoring

The API exposes:

- `GET /api/v1/health` — liveness check, returns `{"status": "ok"}` on a healthy instance
- Prometheus metrics (if enabled) — configure `prometheus.yml` in the repo root and point Prometheus at port 8000

A `prometheus.yml` example is included at the repository root.
