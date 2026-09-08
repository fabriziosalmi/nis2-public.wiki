# Distribuzione

## Sviluppo vs. Produzione

Il repository include due file Docker Compose:

| File | Utilizzo |
|---|---|
| `infra/docker/docker-compose.dev.yml` | Sviluppo locale. Nessun TLS, mount del codice sorgente per il hot reload, mailbox in-memory per le email |
| `infra/docker/docker-compose.prod.yml` | Produzione. Reverse proxy Caddy con TLS automatico da Let's Encrypt, nessun mount di sorgenti, environment impostato a `production` |

`make dev` e `make prod` sono alias per i rispettivi comandi `docker compose up`.

---

## Distribuzione in Produzione

### Prerequisiti

- Server Linux con Docker Engine 24+ e Docker Compose v2
- Porte 80 e 443 aperte nel firewall
- Un nome di dominio (es. `nis2.esempio.it`) con il record A che punta all'IP pubblico del server
- `git` disponibile sul server

### Procedura

**1. Clona e configura**

```bash
git clone https://github.com/fabriziosalmi/nis2-public.git
cd nis2-public
cp .env.example .env
```

**2. Modifica `.env` per la produzione**

Imposta almeno questi valori:

```bash
# Dominio — Caddy lo usa per richiedere il certificato
DOMAIN=nis2.esempio.it

# Genera segreti forti (esegui questi comandi e incolla l'output)
JWT_SECRET=$(openssl rand -base64 32)
DATA_ENCRYPTION_KEY=$(openssl rand -base64 32)
NIS2_APP_PASSWORD=$(openssl rand -base64 24)

# Credenziali PostgreSQL
POSTGRES_PASSWORD=<password-casuale-forte>
# TWO identities. Tenant isolation rests on Postgres row-level security, and
# Postgres bypasses RLS unconditionally for SUPERUSER/BYPASSRLS roles, so the
# application connects as a plain role and something else owns the schema.
# The API refuses to serve in production if its runtime role is privileged.
DATABASE_URL=postgresql+asyncpg://nis2_app:<password>@postgres:5432/nis2
MIGRATION_DATABASE_URL=postgresql+asyncpg://nis2:<password>@postgres:5432/nis2

# Dove il browser raggiunge l'API
NEXT_PUBLIC_API_URL=https://nis2.esempio.it/api

# Modalità produzione
ENVIRONMENT=production
```

Per l'invio di email (reset password):

```bash
SMTP_HOST=smtp.esempio.it
SMTP_PORT=587
SMTP_USER=noreply@esempio.it
SMTP_PASSWORD=<password-smtp>
SMTP_FROM=noreply@esempio.it
SMTP_STARTTLS=true
```

**3. Esegui le migrazioni del database**

```bash
cd packages/api
alembic upgrade head
cd ../..
```

**4. Avvia lo stack di produzione**

```bash
make prod
```

Caddy ottiene e rinnova automaticamente i certificati TLS da Let's Encrypt. La prima richiesta sulla porta 80 avvia la procedura ACME — assicurati che la porta 80 sia raggiungibile prima di avviare lo stack.

---

## Reverse Proxy Caddy

Caddy instrada le richieste in entrata nel modo seguente:

| Path | Destinazione |
|---|---|
| `/api/*` | Backend FastAPI (porta 8000) |
| `/docs`, `/redoc` | Documentazione OpenAPI FastAPI |
| `/.well-known/jwks.json` | Endpoint JWKS (FastAPI) |
| `/.well-known/security.txt` | File di contatto per la sicurezza (FastAPI) |
| Tutto il resto | Frontend Next.js (porta 8077) |

La gestione dei certificati TLS è completamente automatica. Caddy conserva i certificati in un volume Docker (`caddy-data`) che persiste tra i riavvii e gli aggiornamenti.

Il `Caddyfile` si trova in `infra/docker/Caddyfile`. Modificalo per aggiungere header personalizzati, regole di accesso o route aggiuntive.

---

## Operazioni sul Database

### Eseguire le migrazioni

Le migrazioni sono gestite con Alembic. Eseguile sempre prima di avviare una nuova versione dell'API:

```bash
# Applica tutte le migrazioni in sospeso
docker compose -f infra/docker/docker-compose.prod.yml exec api alembic upgrade head

# Controlla la revisione corrente
docker compose -f infra/docker/docker-compose.prod.yml exec api alembic current

# Mostra la cronologia delle migrazioni
docker compose -f infra/docker/docker-compose.prod.yml exec api alembic history
```

### Backup

```bash
# Esporta il database su file
docker compose -f infra/docker/docker-compose.prod.yml exec postgres \
  pg_dump -U nis2 nis2 > backup_$(date +%Y%m%d_%H%M%S).sql

# Ripristina da un backup
cat backup_20260101_120000.sql | \
  docker compose -f infra/docker/docker-compose.prod.yml exec -T postgres \
    psql -U nis2 nis2
```

Automatizza il backup con un cron job sull'host:

```cron
0 2 * * * /opt/nis2/scripts/backup.sh >> /var/log/nis2-backup.log 2>&1
```

### Row-Level Security

Il database di produzione applica la Row-Level Security (RLS) di PostgreSQL su tutte le tabelle con dati tenant. La migrazione `002_add_rls_policies` crea la policy `tenant_isolation`. Il ruolo applicativo deve essere `NOSUPERUSER NOBYPASSRLS` — se non lo è, l'API registra un avviso all'avvio e in `ENVIRONMENT=production` si rifiuta di partire a meno che `RLS_SUPERUSER_OK=1` non sia impostato.

Per verificare:

```sql
SELECT rolsuper, rolbypassrls FROM pg_roles WHERE rolname = 'nis2';
-- Entrambe le colonne devono essere false
```

---

## Scalare i Celery Worker

Aumenta il numero di worker Celery per gestire più scansioni in parallelo:

```bash
docker compose -f infra/docker/docker-compose.prod.yml up -d --scale worker=4
```

Ogni worker utilizza circa 200–400 MB di RAM in base alla concorrenza delle scansioni.

---

## Aggiornamento

```bash
git pull
make prod-down
make prod          # ricostruisce le immagini e riavvia i servizi
# Applica eventuali nuove migrazioni:
docker compose -f infra/docker/docker-compose.prod.yml exec api alembic upgrade head
```

Consulta `CHANGELOG.md` prima di aggiornare — le modifiche incompatibili e i passi di migrazione richiesti sono documentati lì.

---

## Monitoraggio

L'API espone:

- `GET /api/v1/health` — verifica di liveness, restituisce `{"status": "ok"}` su un'istanza sana
- Metriche Prometheus (se abilitate) — configura `prometheus.yml` nella root del repository e punta Prometheus sulla porta 8000

Un file `prometheus.yml` di esempio è incluso nella root del repository.
