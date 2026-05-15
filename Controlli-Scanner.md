# Controlli Scanner

Lo scanner esegue controlli automatici su ogni asset target. Tutti i controlli sono raggruppati per categoria e ogni finding è mappato a uno o più sotto-paragrafi dell'Art. 21 NIS2.

I controlli vengono eseguiti in parallelo tramite `asyncio`. La concorrenza predefinita è 20 task per scansione e può essere regolata per singola scansione o tramite i valori predefiniti a livello di organizzazione.

---

## Port Scanning

Una sonda di connessione TCP asincrona (timeout 2 secondi per porta) viene eseguita su ogni host.

| Porta | Servizio | Condizione di finding |
|---|---|---|
| 21 | FTP | Aperta — trasferimento file in chiaro |
| 22 | SSH | Aperta — esposizione accesso di gestione |
| 23 | Telnet | Aperta — accesso remoto in chiaro |
| 53 | DNS | Aperta — esposizione resolver DNS |
| 80 | HTTP | Aperta — web in chiaro |
| 443 | HTTPS | Aperta — annotata (attesa) |
| 445 | SMB | Aperta — esposizione condivisione file Windows |
| 3306 | MySQL | Aperta — porta database esposta alla rete |
| 3389 | RDP | Aperta — esposizione Desktop Remoto Windows |
| 5432 | PostgreSQL | Aperta — porta database esposta alla rete |
| 6379 | Redis | Aperta — store in-memory esposto alla rete |
| 8080 | HTTP alternativo | Aperta — web in chiaro su porta alternativa |
| 8443 | HTTPS alternativo | Aperta — annotata |
| 27017 | MongoDB | Aperta — porta database esposta alla rete |

Finding generati per: porte di gestione esposte (SSH, RDP, Telnet, SMB), protocolli in chiaro (FTP, HTTP, Telnet) e porte database raggiungibili pubblicamente (MySQL, PostgreSQL, Redis, MongoDB).

**Mappatura NIS2**: Art. 21(e) — acquisizione sicura, 21(h) — crittografia e sicurezza di rete.

---

## TLS/SSL

I controlli TLS si connettono alla porta 443 (e 8443 se aperta) usando il modulo `ssl` di Python.

| Controllo | Cosa verifica |
|---|---|
| Versione del protocollo | Legge la versione TLS negoziata dall'handshake |
| Sondaggio versioni deprecate | Tenta connessioni forzate TLS 1.0 e TLS 1.1 individualmente; segnala se il server le accetta |
| Cipher suite | Riporta il cipher negoziato sulla connessione primaria |
| Catena di certificati | Valida la fiducia della catena con il CA store di sistema |
| Corrispondenza hostname | Verifica che il certificato copra l'hostname richiesto |
| Scadenza certificato | Calcola i giorni alla scadenza; segnala a 30 giorni (warning) e 0 giorni (critical) |

**Condizioni di finding**:
- TLS 1.0 o TLS 1.1 accettati → gravità high
- Certificato auto-firmato o non attendibile → gravità high
- Certificato in scadenza entro 30 giorni → gravità medium; scaduto → critical
- Hostname non corrispondente → gravità critical

**Mappatura NIS2**: Art. 21(h) — crittografia.

---

## Header HTTP di Sicurezza

Lo scanner esegue una richiesta HTTP GET alla root di ogni dominio e ispeziona gli header della risposta.

### Header richiesti

| Header | Scopo | Finding se assente |
|---|---|---|
| `Strict-Transport-Security` | Impone HTTPS, impedisce downgrade di protocollo (HSTS) | Medium |
| `Content-Security-Policy` | Restringe le origini delle risorse, mitiga XSS e injection | Medium |
| `X-Frame-Options` | Previene il clickjacking tramite embedding in iframe | Medium |

### Header che divulgano informazioni

Lo scanner cattura questi header quando presenti e li include nel dettaglio del finding. La loro presenza è informativa — rivelano dettagli sullo stack tecnologico utili agli attaccanti.

| Header | Cosa rivela |
|---|---|
| `Server` | Nome e versione del web server |
| `X-Powered-By` | Runtime o framework |
| `X-AspNet-Version` | Versione ASP.NET |
| `X-Generator` | CMS o generatore |

**Mappatura NIS2**: Art. 21(e) — acquisizione e sviluppo sicuri.

---

## Sicurezza DNS

I controlli DNS usano `dnspython` e vengono eseguiti in un thread executor (DNS è bloccante). I controlli vengono eseguiti solo quando il target è un dominio, non un indirizzo IP o un intervallo CIDR.

| Controllo | Metodo | Condizione di finding |
|---|---|---|
| DNSSEC | Interroga i record `DNSKEY` | Non trovato → informativo |
| Zone transfer (AXFR) | Risolve i record NS, poi tenta AXFR su ogni nameserver | Transfer riuscito → gravità high |
| SPF | Interroga i record TXT per `v=spf1` | Non trovato → gravità medium |
| DMARC | Interroga i record TXT a `_dmarc.<dominio>` per `v=DMARC1` | Non trovato → gravità medium |

**AXFR (Zone Transfer)**: un zone transfer riuscito rivela la zona DNS completa — tutti gli hostname, indirizzi IP e tipi di record — a un richiedente esterno non autenticato. È valutato costantemente come high severity.

**Mappatura NIS2**: Art. 21(e) — configurazione di rete sicura.

---

## Conformità Legale (Italia)

I controlli legali usano un'istanza Chromium headless (playwright) per renderizzare la pagina e analizzare il DOM. Vengono eseguiti solo sui domini root e sui sottodomini `www.` — non su indirizzi IP, sottodomini API o endpoint di servizio.

| Controllo | Cosa cerca | Normativa |
|---|---|---|
| P.IVA | Un pattern di Partita IVA italiana (11 cifre) nel contenuto renderizzato | Obbligo di legge per i siti commerciali italiani |
| Informativa privacy | Parole chiave: `privacy policy`, `informativa privacy`, `informativa sulla privacy` | GDPR Art. 13/14, D.Lgs 196/2003 |
| Banner cookie | Parole chiave: `cookie`, `accetta`, `accept cookies`, `manage cookies` e pattern di consenso cookie | Direttiva ePrivacy, provvedimento Garante cookie |

Questi controlli non costituiscono un audit legale. L'assenza del pattern non dimostra la non conformità (la pagina potrebbe presentare le informazioni in modo diverso). La presenza non garantisce la conformità ai requisiti di contenuto.

**Mappatura NIS2**: Art. 21(a) — politiche di rischio e governance.

---

## Rilevamento Segreti

Lo scanner recupera il corpo HTML delle risposte HTTP e HTTPS e lo analizza alla ricerca di pattern che indicano segreti esposti.

| Pattern | Cosa rileva |
|---|---|
| `AKIA[0-9A-Z]{16}` | ID chiave di accesso AWS IAM |
| `aws_secret_access_key\s*=\s*\S+` | Chiave segreta di accesso AWS |
| `-----BEGIN (RSA\|EC\|DSA) PRIVATE KEY-----` | Chiave privata in formato PEM |
| `ghp_[a-zA-Z0-9]{36}` | Personal access token GitHub |
| `api[_-]?key\s*[:=]\s*.{20,}` | Assegnazione generica di chiave API |
| `eyJ[a-zA-Z0-9_-]+\.[a-zA-Z0-9_-]+\.[a-zA-Z0-9_-]+` | JWT nel sorgente della pagina |

Tutti i pattern rilevati sono segnalati come high o critical. Il valore grezzo del segreto viene oscurato nell'output del finding — vengono registrati solo il tipo di pattern e la posizione.

**Mappatura NIS2**: Art. 21(e) — pratiche di sviluppo sicuro.

---

## WHOIS

I lookup WHOIS recuperano i dati di registrazione per gli asset di tipo dominio.

| Controllo | Cosa legge | Condizione di finding |
|---|---|---|
| Registrar | Nome del registrar del dominio | Informativo |
| Data di scadenza | Scadenza della registrazione del dominio | In scadenza entro 30 giorni → warning; scaduto → critical |
| Name server | Record NS autoritativi | Informativo |
| Paese di registrazione | Paese del registrante | Informativo |

---

## Engine di Conformità

Dopo il completamento di tutti i controlli, l'engine di conformità:

1. Assegna a ogni finding la mappatura al sotto-paragrafo dell'Art. 21 NIS2 in base alla categoria del controllo.
2. Calcola un punteggio di conformità per articolo (0–100) ponderato in base alla gravità dei finding aperti.
3. Produce lo snapshot JSON `compliance_matrix` conservato nel record della scansione.
4. Calcola il `compliance_score` complessivo come media ponderata tra tutti gli articoli.

Formula di punteggio:
- Punteggio base: 100
- Detrazioni: critical −40, high −20, medium −10, low −5, info −1
- Limite inferiore: 0 (il punteggio non può scendere sotto zero)
- I punteggi per articolo vengono mediati per produrre il punteggio complessivo

L'interpretazione del punteggio è volutamente conservativa — un punteggio di 70 significa che ci sono finding aperti significativi, non che l'organizzazione è conforme al 70% alla direttiva.
