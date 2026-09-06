# Riferimento API

L'API REST è disponibile a `http://localhost:8000` (sviluppo) o `https://<DOMAIN>/api` (produzione). Tutte le route hanno il prefisso `/api/v1/`.

Documentazione interattiva:
- Swagger UI: `/docs`
- ReDoc: `/redoc`
- JSON OpenAPI: `/openapi.json`

---

## Autenticazione

Sugli endpoint protetti sono accettati due percorsi di autenticazione:

**Sessione cookie (client web)**
Impostata da `POST /auth/login` o `POST /auth/register`. Le richieste che modificano lo stato devono includere il valore del cookie `csrf_token` come header `X-CSRF-Token` (pattern CSRF double-submit).

**Bearer token (SDK / CLI)**
Header `Authorization: Bearer <jwt>`. L'access token da qualsiasi risposta di login può essere usato direttamente.

Gli endpoint di lettura su scansioni, finding e asset accettano anche una **chiave API** a lunga durata:
`Authorization: Bearer nis2_<chiave>`

Gli endpoint di mutazione (POST, PATCH, DELETE) richiedono sempre una sessione — l'audit log registra l'identità dell'utente operante.

---

## Endpoint di Autenticazione

| Metodo | Path | Descrizione | Auth richiesta |
|---|---|---|---|
| POST | `/api/v1/auth/register` | Registra un nuovo utente e crea un'organizzazione. Restituisce access e refresh token (impostati anche come cookie httpOnly) | No |
| POST | `/api/v1/auth/login` | Ottieni access e refresh token | No |
| POST | `/api/v1/auth/refresh` | Ruota l'access token usando il cookie refresh token. I refresh token sono a uso singolo; riutilizzarne uno revoca l'intera famiglia | No |
| POST | `/api/v1/auth/logout` | Cancella i cookie e revoca il refresh token | Sì |
| GET | `/api/v1/auth/me` | Ottieni il profilo dell'utente corrente | Sì |
| PATCH | `/api/v1/auth/me` | Aggiorna il profilo (nome, locale, avatar). Non accetta campi password | Sì |
| POST | `/api/v1/auth/change-password` | Cambia la password. Verifica `current_password`, hash `new_password`, invalida tutte le altre sessioni. Rate limit: 5/min/IP | Sì |
| POST | `/api/v1/auth/forgot-password` | Avvia il flusso di reset via email. Restituisce sempre 204 (nessuna enumerazione utenti). Rate limit: 5/min/IP | No |
| POST | `/api/v1/auth/reset-password` | Completa il reset con un token a uso singolo e una nuova password. Rate limit: 10/min/IP | No |
| POST | `/api/v1/auth/switch-org` | Cambia l'organizzazione attiva. Body: `{"organization_id": "<uuid>"}`. Emette nuovi token per la nuova org | Sì |
| POST | `/api/v1/auth/totp/setup` | Avvia la configurazione TOTP. Restituisce URI di provisioning TOTP e QR code | Sì |
| POST | `/api/v1/auth/totp/verify` | Verifica un codice TOTP durante la configurazione o il login | Sì / No |
| POST | `/api/v1/auth/totp/disable` | Disabilita TOTP. Richiede un codice TOTP corrente valido | Sì |
| GET | `/.well-known/jwks.json` | Endpoint chiavi pubbliche JWKS (solo modalità RS256) | No |

### Corpo richiesta di registrazione

```json
{
  "email": "utente@esempio.it",
  "password": "PasswordForte1!",
  "full_name": "Mario Rossi",
  "org_name": "Acme Srl"
}
```

### Corpo richiesta di login

```json
{
  "email": "utente@esempio.it",
  "password": "PasswordForte1!",
  "totp_code": "123456"
}
```

`totp_code` è richiesto solo quando TOTP è abilitato per l'account.

---

## Scansioni

| Metodo | Path | Descrizione | Auth |
|---|---|---|---|
| GET | `/api/v1/scans` | Elenca le scansioni. Filtrabile per `status`. Paginato | Sessione o chiave API |
| POST | `/api/v1/scans` | Crea e mette in coda una scansione | Sessione |
| GET | `/api/v1/scans/{scan_id}` | Ottieni dettagli e stato corrente della scansione | Sessione o chiave API |
| DELETE | `/api/v1/scans/{scan_id}` | Elimina una scansione e i suoi finding. Solo admin | Sessione |
| GET | `/api/v1/scans/{scan_id}/results` | Elenca i risultati grezzi della scansione. Paginato | Sessione o chiave API |
| GET | `/api/v1/scans/{scan_id}/findings` | Elenca i finding della scansione. Paginato | Sessione o chiave API |
| POST | `/api/v1/scans/{scan_id}/cancel` | Annulla una scansione in sospeso o in esecuzione | Sessione |
| GET | `/api/v1/scans/{scan_id}/compare/{other_id}` | Confronta due scansioni: delta punteggio, finding nuovi/risolti/persistenti | Sessione o chiave API |

### Corpo richiesta creazione scansione

```json
{
  "asset_ids": ["<uuid>", "<uuid>"],
  "scan_type": "full",
  "dns_checks": true,
  "web_checks": true,
  "port_scan": true,
  "whois_checks": true,
  "concurrency": 20,
  "scan_timeout": 10
}
```

---

## Finding

| Metodo | Path | Descrizione | Auth |
|---|---|---|---|
| GET | `/api/v1/findings` | Elenca tutti i finding. Filtrabile per `severity`, `status`, `category`. Paginato | Sessione o chiave API |
| GET | `/api/v1/findings/stats` | Conteggi finding raggruppati per gravità e stato | Sessione o chiave API |
| GET | `/api/v1/findings/{finding_id}` | Ottieni il dettaglio del finding | Sessione o chiave API |
| PATCH | `/api/v1/findings/{finding_id}` | Aggiorna lo stato o la nota di risoluzione del finding | Sessione |
| POST | `/api/v1/findings/bulk-update` | Aggiorna lo stato di più finding in una richiesta | Sessione |

### Corpo richiesta aggiornamento finding

```json
{
  "status": "acknowledged",
  "resolution_note": "Accettato come rischio noto — host interno non raggiungibile dall'esterno"
}
```

Valori di stato validi: `open`, `acknowledged`, `in_progress`, `resolved`, `accepted_risk`.

---

## Asset

| Metodo | Path | Descrizione | Auth |
|---|---|---|---|
| GET | `/api/v1/assets` | Elenca gli asset. Paginato | Sessione o chiave API |
| POST | `/api/v1/assets` | Crea un asset | Sessione |
| GET | `/api/v1/assets/{asset_id}` | Ottieni il dettaglio dell'asset | Sessione o chiave API |
| PATCH | `/api/v1/assets/{asset_id}` | Aggiorna un asset | Sessione |
| DELETE | `/api/v1/assets/{asset_id}` | Elimina un asset | Sessione |

---

## Report

| Metodo | Path | Descrizione | Auth |
|---|---|---|---|
| POST | `/api/v1/reports/generate` | Mette in coda la generazione del report. Restituisce un task ID | Sessione |
| GET | `/api/v1/reports/status/{task_id}` | Controlla lo stato della generazione del report | Sessione |
| GET | `/api/v1/reports/download/{task_id}` | Scarica il file report generato | Sessione |

Formati validi: `pdf`, `json`, `csv`, `html`, `junit_xml`.

---

## Schedule Scansioni

| Metodo | Path | Descrizione | Auth |
|---|---|---|---|
| GET | `/api/v1/scan-schedules` | Elenca gli schedule | Sessione |
| POST | `/api/v1/scan-schedules` | Crea uno schedule | Sessione |
| GET | `/api/v1/scan-schedules/{schedule_id}` | Ottieni il dettaglio dello schedule | Sessione |
| PATCH | `/api/v1/scan-schedules/{schedule_id}` | Aggiorna uno schedule | Sessione |
| DELETE | `/api/v1/scan-schedules/{schedule_id}` | Elimina uno schedule | Sessione |
| POST | `/api/v1/scan-schedules/{schedule_id}/run-now` | Avvia lo schedule immediatamente | Sessione |

---

## Chiavi API

| Metodo | Path | Descrizione | Auth |
|---|---|---|---|
| GET | `/api/v1/api-keys` | Elenca le chiavi API (solo hash — i valori grezzi non vengono mai restituiti) | Sessione |
| POST | `/api/v1/api-keys` | Crea una chiave API. Il valore grezzo è mostrato una sola volta nella risposta | Sessione |
| DELETE | `/api/v1/api-keys/{key_id}` | Revoca una chiave API | Sessione |

Scope disponibili: `scan:read`, `scan:write`, `finding:read`, `asset:read`, `report:read`.

---

## Governance

| Metodo | Path | Descrizione | Auth |
|---|---|---|---|
| GET | `/api/v1/governance/checklist` | Elenca le voci della checklist con stato | Sessione |
| PATCH | `/api/v1/governance/checklist/{item_id}` | Aggiorna stato, responsabile o evidenza di una voce | Sessione |
| GET | `/api/v1/governance/risk-summary` | Riepilogo registro rischi per articolo NIS2 | Sessione |
| POST | `/api/v1/governance/sync-risk` | Sincronizza i finding dello scanner nel registro rischi | Sessione |

---

## Fornitori

| Metodo | Path | Descrizione | Auth |
|---|---|---|---|
| GET | `/api/v1/vendors` | Elenca i fornitori | Sessione |
| POST | `/api/v1/vendors` | Aggiunge un fornitore | Sessione |
| GET | `/api/v1/vendors/{vendor_id}` | Ottieni dettaglio e punteggio del fornitore | Sessione |
| PATCH | `/api/v1/vendors/{vendor_id}` | Aggiorna un fornitore | Sessione |
| DELETE | `/api/v1/vendors/{vendor_id}` | Elimina un fornitore | Sessione |
| GET | `/api/v1/vendors/score-formula` | Restituisce la formula di scoring documentata con i pesi | Sessione |

---

## Incidenti

| Metodo | Path | Descrizione | Auth |
|---|---|---|---|
| GET | `/api/v1/incidents` | Elenca gli incidenti | Sessione |
| POST | `/api/v1/incidents` | Crea un incidente | Sessione |
| GET | `/api/v1/incidents/{incident_id}` | Ottieni il dettaglio dell'incidente | Sessione |
| PATCH | `/api/v1/incidents/{incident_id}` | Aggiorna un incidente | Sessione |
| DELETE | `/api/v1/incidents/{incident_id}` | Elimina un incidente | Sessione |
| POST | `/api/v1/incidents/{incident_id}/early-warning` | Genera il JSON Early Warning per il CSIRT | Sessione |

---

## Monitor Incidenti

Vista in sola lettura sugli incidenti Art. 23, che aggiunge lo stato delle scadenze usato dalla pagina Incidenti della dashboard (early warning 24 ore, notifica 72 ore, relazione finale 1 mese).

| Metodo | Path | Descrizione | Auth |
|---|---|---|---|
| GET | `/api/v1/incident-monitor` | Elenca gli incidenti con stato delle scadenze e conto alla rovescia | Sessione |
| GET | `/api/v1/incident-monitor/{incident_id}` | Stato delle scadenze di un singolo incidente | Sessione |

Per creare o modificare un incidente si usa `/incidents`: questo router si limita a riferire.

---

## Certificati

| Metodo | Path | Descrizione | Auth |
|---|---|---|---|
| POST | `/api/v1/certificates/check` | Verifica il certificato TLS di un target | Sessione, ruolo `admin` o `auditor` |
| POST | `/api/v1/certificates/bulk-check` | Verifica più target in una sola chiamata | Sessione, ruolo `admin` o `auditor` |
| GET | `/api/v1/certificates/ct-logs` | Voci dei log di Certificate Transparency per un dominio | Sessione |

I target vengono validati prima della connessione e le porte non TLS sono rifiutate.

---

## Organizzazioni e Membri

| Metodo | Path | Descrizione | Auth |
|---|---|---|---|
| POST | `/api/v1/organizations` | Crea un'organizzazione | Sessione |
| GET | `/api/v1/organizations` | Elenca le organizzazioni di cui fai parte | Sessione |
| GET | `/api/v1/organizations/{org_id}` | Dettaglio dell'organizzazione | Sessione |
| PATCH | `/api/v1/organizations/{org_id}` | Aggiorna un'organizzazione | Sessione |
| GET | `/api/v1/organizations/{org_id}/members` | Elenca i membri | Sessione |
| POST | `/api/v1/organizations/{org_id}/members` | Invita un membro | Sessione |
| PATCH | `/api/v1/organizations/{org_id}/members/{member_id}` | Cambia il ruolo di un membro | Sessione |
| DELETE | `/api/v1/organizations/{org_id}/members/{member_id}` | Rimuovi un membro | Sessione |

L'appartenenza è ciò che delimita ogni altra risorsa: sono queste route a decidere chi può vedere una scansione.

---

## Remediation

| Metodo | Path | Descrizione | Auth |
|---|---|---|---|
| GET | `/api/v1/remediation/playbooks` | Elenca i playbook di remediation | Sessione |
| GET | `/api/v1/remediation/playbooks/{playbook_id}` | Dettaglio del playbook | Sessione |
| GET | `/api/v1/remediation/for-finding/{finding_id}` | Il playbook che si applica a un finding | Sessione |
| GET | `/api/v1/remediation/estimate/{scan_id}` | Stima dello sforzo di remediation per una scansione | Sessione |
| POST | `/api/v1/remediation/explain` | Spiega un finding in forma discorsiva | Sessione |

---

## Export ACN (Italia)

| Metodo | Path | Descrizione | Auth |
|---|---|---|---|
| GET | `/api/v1/acn-export/art18` | Esporta l'inventario fornitori in formato ACN Art. 18 | Sessione |
| GET | `/api/v1/acn-export/bia` | Esporta la Business Impact Analysis in formato ACN BIA | Sessione |

---

## Sistema

| Metodo | Path | Descrizione | Auth |
|---|---|---|---|
| GET | `/api/v1/health` | Verifica di liveness. Restituisce `{"status": "ok"}` | No |
| GET | `/.well-known/security.txt` | File di contatto per la sicurezza (RFC 9116) | No |
| GET | `/.well-known/jwks.json` | Chiavi pubbliche JWKS (solo modalità RS256) | No |

---

## Paginazione

Gli endpoint di elenco accettano i parametri di query `skip` (offset) e `limit` (dimensione pagina):

```
GET /api/v1/findings?skip=0&limit=50&severity=high
```

Le risposte includono un campo `total` per il conteggio non filtrato.

---

## Risposte di Errore

Tutti gli errori restituiscono un corpo JSON:

```json
{
  "detail": "Il token di reset non è valido o è scaduto"
}
```

| Stato | Significato |
|---|---|
| 400 | Richiesta non valida — input non valido o violazione di regola di business |
| 401 | Non autenticato — credenziali mancanti o non valide |
| 403 | Vietato — autenticato ma ruolo o scope insufficiente |
| 404 | Risorsa non trovata nell'organizzazione corrente |
| 409 | Conflitto — es. email già registrata |
| 422 | Errore di validazione — violazione dello schema del corpo della richiesta |
| 429 | Limite di rate superato |
| 500 | Errore interno del server |
