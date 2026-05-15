# Configurazione

Tutta la configurazione è gestita tramite variabili d'ambiente nel file `.env`. Copia `.env.example` in `.env` prima del primo avvio. Le variabili indicate come **obbligatorie in produzione** non hanno un valore predefinito sicuro e devono essere impostate esplicitamente quando `ENVIRONMENT=production`.

---

## Ambiente Applicativo

| Variabile | Predefinito | Descrizione |
|---|---|---|
| `ENVIRONMENT` | `development` | Imposta a `production` per abilitare la validazione JWT, il CORS restrittivo, i controlli RLS all'avvio e disabilitare la mailbox di sviluppo |

---

## Database

| Variabile | Predefinito | Descrizione |
|---|---|---|
| `DATABASE_URL` | `postgresql+asyncpg://nis2:nis2secret@postgres:5432/nis2` | Stringa di connessione asincrona usata da FastAPI e SQLAlchemy |
| `DATABASE_URL_SYNC` | `postgresql://nis2:nis2secret@postgres:5432/nis2` | Stringa di connessione sincrona usata da Alembic per le migrazioni |
| `POSTGRES_USER` | `nis2` | Utente PostgreSQL creato dal servizio Docker `postgres` |
| `POSTGRES_PASSWORD` | `nis2secret` | **Obbligatorio in produzione** — sostituire con un valore casuale forte |
| `POSTGRES_DB` | `nis2` | Nome del database PostgreSQL |

---

## Redis

| Variabile | Predefinito | Descrizione |
|---|---|---|
| `REDIS_URL` | `redis://redis:6379/0` | Connessione Redis per cache e sessioni |

---

## Autenticazione (JWT)

| Variabile | Predefinito | Descrizione |
|---|---|---|
| `JWT_SECRET` | — | **Obbligatorio** — chiave segreta per firmare i token JWT. Genera con `openssl rand -hex 32`. Minimo 32 caratteri |
| `JWT_ALGORITHM` | `HS256` | Algoritmo di firma. Supporta `HS256` e `RS256`. RS256 richiede `JWT_PRIVATE_KEY` e `JWT_PUBLIC_KEY` |
| `JWT_PRIVATE_KEY` | — | Chiave privata RSA in formato PEM, necessaria quando `JWT_ALGORITHM=RS256` |
| `JWT_PUBLIC_KEY` | — | Chiave pubblica RSA in formato PEM, necessaria quando `JWT_ALGORITHM=RS256`. Esposta all'endpoint `GET /.well-known/jwks.json` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | Durata del token di accesso in minuti |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `7` | Durata del refresh token in giorni. I refresh token sono a uso singolo con rotazione tracciata |

### Generazione chiavi RS256

```bash
openssl genpkey -algorithm RSA -out chiave_privata.pem -pkeyopt rsa_keygen_bits:2048
openssl rsa -pubout -in chiave_privata.pem -out chiave_pubblica.pem
```

Imposta `JWT_PRIVATE_KEY` e `JWT_PUBLIC_KEY` con il contenuto di questi file.

---

## Reset Password

| Variabile | Predefinito | Descrizione |
|---|---|---|
| `PUBLIC_URL` | `http://localhost:8077` | URL base incluso nelle email di reset: `${PUBLIC_URL}/reset-password?token=…` |
| `RESET_TOKEN_TTL_MINUTES` | `30` | Durata del token in minuti. I token sono a uso singolo; una volta consumati vengono rifiutati anche entro il TTL |
| `SMTP_HOST` | `` (mailbox sviluppo) | Hostname del relay SMTP. Lasciare vuoto in sviluppo — le email vengono catturate in-process e accessibili a `GET /api/v1/auth/debug/last-email` (solo ambienti non-production) |
| `SMTP_PORT` | `587` | Porta SMTP |
| `SMTP_USER` | — | Username per l'autenticazione SMTP |
| `SMTP_PASSWORD` | — | Password per l'autenticazione SMTP |
| `SMTP_FROM` | `noreply@nis2.local` | Indirizzo mittente nelle email in uscita |
| `SMTP_STARTTLS` | `true` | Emette `STARTTLS` dopo `EHLO` (standard per porte 25/587) |
| `SMTP_SSL` | `false` | Avvolge la connessione in TLS dall'inizio (porta 465). Mutuamente esclusivo con `SMTP_STARTTLS` |

---

## Celery (Coda Task)

| Variabile | Predefinito | Descrizione |
|---|---|---|
| `CELERY_BROKER_URL` | `redis://redis:6379/1` | Message broker Celery (database Redis 1) |
| `CELERY_RESULT_BACKEND` | `redis://redis:6379/2` | Storage risultati Celery (database Redis 2) |
| `CELERY_WORKER` | — | Impostato a `1` nel servizio Docker del worker. Passa SQLAlchemy a NullPool per evitare conflitti di event-loop tra task |

---

## Report

| Variabile | Predefinito | Descrizione |
|---|---|---|
| `REPORT_TTL_DAYS` | `30` | Giorni di conservazione dei file di report generati. Un task Celery Beat giornaliero rimuove i file più vecchi di questo valore dal volume condiviso `reports-data` |

---

## Frontend (Next.js)

| Variabile | Predefinito | Descrizione |
|---|---|---|
| `NEXTAUTH_URL` | `http://localhost:8077` | URL base di NextAuth. In produzione impostare all'URL HTTPS pubblico |
| `NEXTAUTH_SECRET` | — | **Obbligatorio** — segreto di cifratura sessione NextAuth. Genera con `openssl rand -hex 32` |
| `API_URL` | `http://localhost:8000` | URL API interno usato dal rendering server-side di Next.js |
| `NEXT_PUBLIC_API_URL` | `http://localhost:8000` | URL API pubblico usato dal browser. In produzione impostare all'URL HTTPS pubblico |

---

## Caddy (Reverse Proxy)

| Variabile | Predefinito | Descrizione |
|---|---|---|
| `DOMAIN` | `nis2.yourdomain.com` | Dominio per il TLS automatico di Caddy. Caddy richiede un certificato Let's Encrypt per questo dominio al primo avvio |

---

## Row-Level Security

| Variabile | Predefinito | Descrizione |
|---|---|---|
| `RLS_SUPERUSER_OK` | — | Impostare a `1` per sopprimere l'errore di avvio quando il ruolo database è `SUPERUSER` o `BYPASSRLS`. Sconsigliato in produzione — provisionare un ruolo applicativo non-superuser |

---

## Valori Predefiniti dello Scanner

Il comportamento dello scanner è configurabile per singola scansione o a livello di organizzazione. I valori predefiniti a livello org sono modificabili da **Impostazioni** nella dashboard.

| Parametro | Predefinito | Descrizione |
|---|---|---|
| `scan_timeout` | `10` (secondi) | Timeout di rete per singolo controllo |
| `concurrency` | `20` | Task paralleli massimi per singola scansione |
| `max_hosts` | `0` (illimitato) | Numero massimo di host per scansione |
| `dns_checks` | `true` | Abilita controlli di sicurezza DNS |
| `web_checks` | `true` | Abilita controlli header HTTP e TLS |
| `port_scan` | `true` | Abilita port scanning TCP |
| `whois_checks` | `true` | Abilita lookup WHOIS |
