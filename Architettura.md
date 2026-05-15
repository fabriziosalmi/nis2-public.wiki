# Architettura

## Panoramica dei Componenti

```
Browser
  |
  v
Caddy  (reverse proxy, TLS automatico)
  |
  +---> Next.js 15  (frontend, porta 8077)
  |       React, shadcn/ui, Tailwind CSS
  |
  +---> FastAPI  (API, porta 8000)
          |
          +---> PostgreSQL  (storage persistente, porta 5432)
          |       Row-Level Security per organizzazione
          |
          +---> Redis  (cache, sessioni, broker Celery)
          |       Database 0 (sessioni), 1 (broker), 2 (risultati)
          |
          +---> Celery Worker  (esecuzione scansioni, generazione report)
          |       asyncio + aiohttp + dnspython + playwright
          |
          +---> Celery Beat  (dispatch scansioni schedulate, alert scadenze)
```

---

## Struttura del Monorepo

| Path | Tecnologia | Scopo |
|---|---|---|
| `packages/scanner` | Python 3.12, aiohttp, asyncio, dnspython, playwright | Engine di scansione e controlli di conformità NIS2 |
| `packages/api` | FastAPI, Pydantic v2, SQLAlchemy 2 (async), Alembic, Celery | REST API, autenticazione, definizioni task, migrazioni |
| `packages/web` | Next.js 15, React 19, shadcn/ui, Tailwind CSS, NextAuth | Dashboard frontend |
| `infra/docker` | Docker Compose, Caddy | Orchestrazione sviluppo e produzione |
| `scripts/` | Python | Seed database e helper per migrazioni |
| `docs/` | VitePress | Sorgenti documentazione |

---

## Flusso Dati

### Scansione manuale

1. L'utente crea una scansione tramite la dashboard o `POST /api/v1/scans`.
2. L'API valida la richiesta, crea un record `scans` in PostgreSQL con stato `pending` e invia un task Celery.
3. Il Celery worker raccoglie il task. Per ogni asset target, invoca l'engine di scansione.
4. Lo scanner esegue i controlli in parallelo con `asyncio`. Le richieste HTTP usano `aiohttp`. I lookup DNS usano `dnspython` in un thread executor. L'analisi delle pagine legali usa un'istanza Chromium headless tramite `playwright`.
5. I risultati passano attraverso l'engine di conformità, che mappa ogni finding ai sotto-paragrafi dell'Art. 21 NIS2 e calcola la gravità.
6. I finding vengono scritti nella tabella `findings`. Il campo JSON `compliance_matrix` del record `scans` viene popolato. Lo stato della scansione viene impostato a `completed`.
7. Il frontend effettua polling su `GET /api/v1/scans/{scan_id}` e mostra i risultati quando lo stato raggiunge `completed`.

### Scansioni schedulate

1. Un admin o auditor crea uno schedule con un'espressione cron tramite la dashboard o `POST /api/v1/scan-schedules`.
2. Celery Beat valuta le espressioni cron rispetto all'orologio corrente e invia task di scansione alla cadenza configurata.
3. L'esecuzione è identica a una scansione manuale dal passo 3 in poi.

### Generazione report

1. L'utente richiede `POST /api/v1/reports/generate` con un ID scansione e un formato.
2. Un task Celery genera il file nel formato richiesto (PDF, JSON, CSV, HTML o JUnit XML).
3. Il file viene scritto sul volume Docker `reports-data` condiviso tra worker e container API.
4. Il risultato del task (percorso file e metadati) viene conservato in Redis come risultato Celery.
5. L'utente fa polling su `GET /api/v1/reports/status/{task_id}` e scarica tramite `GET /api/v1/reports/download/{task_id}`.

### Alert scadenze Art. 23

1. Celery Beat esegue un task di controllo scadenze ogni 15 minuti.
2. Per ogni incidente aperto, calcola il tempo rimanente alle soglie CSIRT di 24 h, 72 h e 1 mese.
3. Quando una soglia è entro 2 ore o è appena scaduta, viene inviato un alert a tutti i canali di notifica configurati (email, webhook, Slack).
4. Una chiave Redis impedisce alert duplicati per lo stesso incidente e la stessa soglia entro una finestra di deduplicazione.

---

## Schema del Database

| Tabella | Descrizione |
|---|---|
| `users` | Account utente — email, hash bcrypt della password, nome, flag attivo, `password_changed_at`, campi TOTP |
| `organizations` | Organizzazioni tenant — nome, slug |
| `memberships` | Coppie utente-organizzazione con ruolo (`admin`, `auditor`, `viewer`) |
| `assets` | Target di scansione — nome, tipo target, valore target, tag, IP fissato |
| `scans` | Esecuzioni di scansione — stato, snapshot config, timestamp, compliance matrix, punteggi |
| `scan_results` | Output grezzo per target per scansione |
| `findings` | Risultati individuali dei controlli — gravità, articolo NIS2, categoria, stato, remediation |
| `scan_schedules` | Schedule cron — espressione, snapshot config, flag attivo |
| `api_keys` | Chiavi API a lunga durata — hash bcrypt della chiave grezza, scope, ultimo utilizzo |
| `notification_channels` | Configurazione canali di notifica per organizzazione (email, webhook, Slack) |
| `audit_logs` | Audit trail per richiesta — azione, tipo risorsa, ID risorsa, IP, user agent |
| `password_reset_tokens` | Token di reset a uso singolo — hash SHA-256, scadenza, timestamp `used_at` |
| `revoked_tokens` | JTI di refresh token revocati per la catena di rotazione a uso singolo |
| `vendors` | Inventario fornitori — nome, criticità, campi scoring, rilevanza ACN |
| `business_processes` | Inventario processi BIA — RTO, RPO, MTPD, dimensioni di impatto |
| `incidents` | Record incidenti — tassonomia, timeline, tracking scadenze CSIRT |

### Multi-tenancy e Row-Level Security

Ogni tabella visibile all'utente, eccetto `users`, `organizations`, `memberships` e le tabelle correlate all'autenticazione, porta una colonna `organization_id`. La Row-Level Security (RLS) di PostgreSQL applica l'isolamento a livello di database:

- La migrazione `002_add_rls_policies` abilita RLS e crea la policy `tenant_isolation` su tutte le tabelle tenant.
- Ogni richiesta imposta `app.current_org_id` come variabile locale di sessione PostgreSQL prima di eseguire le query.
- Il predicato della policy RLS: `organization_id::text = current_setting('app.current_org_id', true) OR current_setting('app.bypass_rls', true) = 'on'`
- Il percorso `app.bypass_rls = 'on'` è usato solo per operazioni di bootstrap (creazione utente, creazione org) nella stessa transazione, poi viene azzerato automaticamente alla chiusura della transazione.

Il ruolo applicativo del database deve essere `NOSUPERUSER NOBYPASSRLS`. I ruoli superuser bypassano RLS incondizionatamente. Se l'applicazione si connette come superuser, l'API registra un avviso e in `ENVIRONMENT=production` si rifiuta di avviarsi.

---

## Modello di Autenticazione

### Sessione (web)

1. `POST /auth/login` imposta tre cookie httpOnly: `access_token`, `refresh_token`, `csrf_token`.
2. Le richieste che modificano lo stato devono includere il valore di `csrf_token` come header `X-CSRF-Token` (CSRF double-submit).
3. `POST /auth/refresh` emette un nuovo access token e ruota il refresh token. I refresh token sono a uso singolo; riutilizzare un token consumato revoca l'intera famiglia (tracciamento jti in `revoked_tokens`).

### Bearer token (API / SDK)

Il JWT da qualsiasi risposta di login può essere passato anche come `Authorization: Bearer <token>`. Non è richiesto alcun cookie.

### Chiave API

Le chiavi a lunga durata con prefisso `nis2_` sono accettate sugli endpoint di lettura senza cookie. Le chiavi portano scope espliciti e vengono validati rispetto allo scope richiesto dall'endpoint ad ogni richiesta.

### TOTP MFA

Dopo la validazione della password, se l'utente ha TOTP abilitato, il flusso di login richiede un ulteriore `POST /auth/totp/verify` con un codice TOTP valido a 6 cifre prima di emettere i token.

### Supporto RS256

Quando `JWT_ALGORITHM=RS256`, i token sono firmati con la chiave privata RSA e possono essere verificati da sistemi terzi usando la chiave pubblica pubblicata a `GET /.well-known/jwks.json` in formato JWKS standard.

---

## Riepilogo Controlli di Sicurezza

| Controllo | Implementazione |
|---|---|
| Isolamento tenant | PostgreSQL RLS (policy `tenant_isolation`, `FORCE ROW LEVEL SECURITY`) |
| Autenticazione | JWT (HS256 o RS256), cookie httpOnly, CSRF double-submit |
| Autenticazione a due fattori | TOTP (RFC 6238) per utente |
| Integrità sessione | Rotazione refresh token con revoca per famiglia |
| Sicurezza password | Hash bcrypt, watermark `password_changed_at` per invalidazione cross-sessione |
| Rate limiting | SlowAPI su tutti gli endpoint di autenticazione e sensibili |
| Audit trail | `audit_logs` per richiesta con azione, risorsa, IP e user agent |
| Sicurezza contenuti | Content-Security-Policy, X-Frame-Options, HSTS (tramite Caddy) |
| Scope chiavi API | Enforcement scope per endpoint tramite `dual_auth_with_scope()` |
| Rilevamento segreti | gitleaks sull'intera storia git in CI |
| Audit dipendenze | pip-audit (Python) e npm audit (Node.js) in CI |
