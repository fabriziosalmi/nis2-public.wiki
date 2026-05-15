# Rotazione Segreti

## Segreti Richiesti

| Segreto | Posizione | Scopo | Rotazione raccomandata |
|---|---|---|---|
| `JWT_SECRET` | `.env` | Firma gli access token e refresh token | Ogni 90 giorni |
| `NEXTAUTH_SECRET` | `.env` | Firma i cookie di sessione Next.js | Ogni 90 giorni |
| `POSTGRES_PASSWORD` | `.env` | Autenticazione PostgreSQL | Ogni 180 giorni |
| `JWT_PRIVATE_KEY` | `.env` | Chiave di firma JWT RS256 (se RS256 è in uso) | Ogni 180 giorni |
| `SMTP_PASSWORD` | `.env` | Autenticazione relay SMTP | Secondo necessità |

Effettua la rotazione anche dopo ogni cambio nel team e dopo qualsiasi esposizione confermata o sospetta delle credenziali.

---

## Generare Segreti Forti

```bash
# Segreto casuale a 256 bit (raccomandato per JWT_SECRET, NEXTAUTH_SECRET)
openssl rand -hex 32

# Segreto casuale in Base64 (alternativa)
openssl rand -base64 32

# Python
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

I segreti devono essere composti da almeno 32 caratteri di dati casuali. Non usare frasi mnemoniche, parole del dizionario o derivazioni di informazioni pubbliche.

---

## Procedure di Rotazione

### JWT_SECRET

**Impatto**: tutti gli access token e refresh token esistenti diventano immediatamente non validi. Tutti gli utenti vengono disconnessi.

```bash
# 1. Genera un nuovo segreto
NEW_SECRET=$(openssl rand -hex 32)

# 2. Aggiorna .env
sed -i "s/^JWT_SECRET=.*/JWT_SECRET=$NEW_SECRET/" .env

# 3. Riavvia API e Celery worker (leggono JWT_SECRET all'avvio)
docker compose -f infra/docker/docker-compose.prod.yml restart api worker

# 4. Verifica che l'API sia sana
curl -s https://nis2.esempio.it/api/v1/health
```

Non esiste un periodo di grazia con doppia chiave. La rotazione invalida tutte le sessioni simultaneamente.

### NEXTAUTH_SECRET

**Impatto**: tutte le sessioni frontend vengono invalidate. Gli utenti vengono disconnessi dalla dashboard web.

```bash
NEW_SECRET=$(openssl rand -hex 32)
sed -i "s/^NEXTAUTH_SECRET=.*/NEXTAUTH_SECRET=$NEW_SECRET/" .env
docker compose -f infra/docker/docker-compose.prod.yml restart web
```

### POSTGRES_PASSWORD

**Impatto**: richiede un aggiornamento coordinato di PostgreSQL e dell'applicazione. Comporta una breve finestra di downtime.

```bash
# 1. Cambia la password in PostgreSQL
docker compose -f infra/docker/docker-compose.prod.yml exec postgres \
  psql -U nis2 -c "ALTER USER nis2 PASSWORD '<nuova-password>';"

# 2. Aggiorna .env (DATABASE_URL, DATABASE_URL_SYNC, POSTGRES_PASSWORD)
# Modifica .env manualmente per ogni riga

# 3. Riavvia API e worker
docker compose -f infra/docker/docker-compose.prod.yml restart api worker
```

### Chiave Privata RS256 (JWT_PRIVATE_KEY)

**Impatto**: tutti i token esistenti firmati con la vecchia chiave diventano non validi. La vecchia chiave pubblica deve rimanere nell'endpoint JWKS brevemente se sistemi terzi la memorizzano nella cache.

```bash
# 1. Genera una nuova coppia di chiavi
openssl genpkey -algorithm RSA -out nuova_chiave_privata.pem -pkeyopt rsa_keygen_bits:2048
openssl rsa -pubout -in nuova_chiave_privata.pem -out nuova_chiave_pubblica.pem

# 2. Aggiorna JWT_PRIVATE_KEY e JWT_PUBLIC_KEY in .env

# 3. Riavvia l'API
docker compose -f infra/docker/docker-compose.prod.yml restart api
```

I sistemi terzi che memorizzano nella cache la risposta JWKS potrebbero non riuscire a verificare i nuovi token fino alla scadenza della loro cache. Se questo è un problema, mantieni entrambe le chiavi nella risposta JWKS per un periodo di TTL della cache prima di rimuovere quella vecchia.

---

## Checklist di Sicurezza

Prima di andare in produzione:

- [ ] `.env` è nel `.gitignore` e non è versionato nel repository
- [ ] Tutti i segreti sono composti da almeno 32 caratteri di dati casuali
- [ ] `JWT_SECRET` e `NEXTAUTH_SECRET` sono valori diversi tra loro
- [ ] I segreti di produzione differiscono dai valori predefiniti di sviluppo e da qualsiasi valore segnaposto usato in CI/CD
- [ ] I permessi del file `.env` sono limitati: `chmod 600 .env`
- [ ] I segreti non vengono scritti nei log dell'applicazione

Dopo un cambio nel team:
- [ ] `JWT_SECRET` ruotato (invalida eventuali token in loro possesso)
- [ ] `POSTGRES_PASSWORD` ruotato se avevano accesso al database
- [ ] Tutte le chiavi API create da loro revocate in **Impostazioni > Chiavi API**

---

## Raccomandazioni per la Produzione

**Usa un secrets manager** dove l'infrastruttura lo consente. Opzioni:
- HashiCorp Vault: inietta i segreti come variabili d'ambiente nei container
- AWS Secrets Manager o GCP Secret Manager: recupera all'avvio del container
- Docker secrets (modalità Swarm) o Kubernetes secrets

**Imposta promemoria di rotazione** nel calendario del team. Un ciclo di rotazione a 90 giorni equivale a tre promemoria l'anno per i segreti JWT e di sessione.

**Controlla i permessi di accesso a `.env`**. Su un deployment su server singolo, limita i permessi di lettura all'utente che esegue Docker:
```bash
chmod 600 .env
chown <utente-docker>:<gruppo-docker> .env
```

**Non registrare segreti nei log**. Verifica che la configurazione di logging non includa dump di variabili d'ambiente, corpi completi di richieste HTTP (che potrebbero contenere password) o stack trace che includono valori segreti.
