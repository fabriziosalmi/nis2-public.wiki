# Checklist Governance

La checklist a 30 voci copre i requisiti organizzativi e di processo di NIS2 che non possono essere verificati dallo scanner automatico. Incrocia i sotto-paragrafi dell'Art. 21 NIS2 e la trasposizione italiana D.Lgs 138/2024.

## Come Utilizzarla

1. **Valutazione**: esamina ogni voce e registra lo stato corrente (`pending`, `in_progress`, `compliant`, `not_applicable`).
2. **Assegnazione**: assegna un responsabile ad ogni voce aperta — un ruolo aziendale, non il nome di una persona, affinché sopravviva ai cambiamenti organizzativi.
3. **Evidenza**: allega riferimenti documentali (nomi di policy, numeri di versione, date di approvazione del CDA) nel campo evidenza.
4. **Cadenza di revisione**: rivedi la checklist mensilmente in un comitato di sicurezza o di gestione. Trimestralmente come minimo.
5. **Integrazione**: usa `POST /api/v1/governance/sync-risk` per escalare automaticamente le voci della checklist quando lo scanner trova finding HIGH o CRITICAL aperti nell'area dell'articolo NIS2 corrispondente.

La checklist è disponibile nella piattaforma sotto **Governance > Checklist** e tramite API a `GET /api/v1/governance/checklist`.

---

## Priorità Critica — Esposizione Legale e Rischio Operativo

Queste voci comportano il rischio legale o operativo più elevato se assenti. Affrontale prima di tutto.

| # | Voce | Riferimento NIS2 | Note |
|---|---|---|---|
| 1 | **Classificazione dell'ente** — conferma definitiva se l'organizzazione è un'entità "Essenziale" o "Importante" ai sensi del D.Lgs 138/2024 | Art. 3 | Determina quali obblighi si applicano e entro quando |
| 2 | **Registrazione al portale ACN** — organizzazione registrata sul portale dell'Agenzia per la Cybersicurezza Nazionale | Art. 27 (D.Lgs 138/2024) | Obbligo formale primario per le entità italiane |
| 3 | **Responsabilità del CDA** — l'organo di governo ha formalmente assunto la responsabilità della cybersicurezza (verbale del CDA, delibera) | Art. 20 | Obbligatorio: il CDA non può delegare la responsabilità |
| 4 | **Formazione del management** — i membri dell'organo di governo hanno partecipato alla formazione obbligatoria in cybersicurezza | Art. 20 | Il contenuto della formazione deve coprire gli obblighi NIS2 |
| 5 | **MFA sugli accessi privilegiati** — autenticazione a più fattori attiva su tutti gli accessi remoti (VPN, cloud admin) e gli account privilegiati | Art. 21(j) | Controllo tecnico; verificabile con lo scanner per i sistemi esposti |
| 6 | **Backup offline o immutabili** — dati critici con copia disconnessa dalla rete o immutabile (anti-ransomware) | Art. 21(c) | La cadenza del test di ripristino è tracciata separatamente nella voce 19 |
| 7 | **Procedura di notifica incidenti (24h/72h)** — procedura scritta che specifica chi contatta il CSIRT Italia entro 24 ore e come | Art. 23 | La piattaforma traccia le scadenze; la procedura stessa è un documento di governance |
| 8 | **Inventario degli asset** — inventario aggiornato di hardware, software e dati | Art. 21(a) | Fondamento di tutte le misure di gestione del rischio |
| 9 | **Gestione delle vulnerabilità (patching)** — patch di sicurezza critiche applicate entro timeframe definiti (raccomandato: 48–72 ore per CVE critici) | Art. 21(e) | Lo scanner rileva l'esposizione tecnica; il processo di patching è organizzativo |
| 10 | **Budget per la cybersicurezza** — budget specifico e adeguato allocato per le attività di conformità NIS2 | Art. 20 | Decisione del CDA; documentata nell'approvazione del budget |

---

## Alta Priorità — Processi Core di Gestione del Rischio

Definiscono la capacità dell'organizzazione di gestire e rispondere al rischio informatico.

| # | Voce | Riferimento NIS2 | Note |
|---|---|---|---|
| 11 | **Valutazione del rischio** — analisi formale del rischio informatico condotta su tutti gli asset critici | Art. 21(a) | Il registro rischi della piattaforma si sincronizza dai finding dello scanner |
| 12 | **Policy di sicurezza delle informazioni** — documento "master" approvato che definisce le regole di sicurezza aziendali | Art. 21(a) | Deve essere approvato dal CDA e rivisto annualmente |
| 13 | **Mappatura dei fornitori (supply chain)** — elenco dei fornitori critici (MSP, software, cloud, IT in outsourcing) | Art. 21(d) | Fondamento della gestione del rischio nella supply chain |
| 14 | **Sicurezza della supply chain** — requisiti di sicurezza e clausole di notifica degli incidenti inclusi nei contratti con i fornitori | Art. 21(d) | Il modulo Vendor traccia i campi contrattuali e il punteggio |
| 15 | **Piano di risposta agli incidenti (IR Plan)** — piano tecnico per contenere ed eradicare un attacco | Art. 21(b) | Distinto dalla procedura di notifica (voce 7) |
| 16 | **Piano di continuità operativa (BCP)** — procedure per continuare a operare (anche manualmente) se i sistemi IT sono inattivi | Art. 21(c) | Il modulo BIA supporta la definizione di RTO/RPO/MTPD |
| 17 | **Piano di disaster recovery (DR)** — ripristino dei sistemi IT dopo un disastro, con RTO e RPO definiti | Art. 21(c) | Deve essere testato — cadenza test nella voce 18 |
| 18 | **Test del DR** — piano di disaster recovery testato almeno annualmente | Art. 21(c) | Evidenza: data del test, perimetro, esiti, elenco gap |
| 19 | **Test di ripristino backup** — ripristino dati testato almeno ogni 6 mesi | Art. 21(c) | Distinto dall'esistenza del backup (voce 6) |
| 20 | **Controllo accessi (least privilege)** — i dipendenti hanno solo i permessi strettamente necessari al proprio ruolo | Art. 21(j) | Nessun account local admin universale; revisioni degli accessi documentate |

---

## Media Priorità — Igiene Tecnica e Organizzativa

Necessaria per la conformità NIS2 completa e per ridurre il rischio residuo.

| # | Voce | Riferimento NIS2 | Note |
|---|---|---|---|
| 21 | **Segmentazione della rete** — reti di produzione/OT separate da reti di ufficio e guest | Art. 21(e) | Lo scanner verifica l'esposizione esterna; la segmentazione interna è organizzativa |
| 22 | **Formazione dei dipendenti** — programma continuo di anti-phishing e sensibilizzazione alla sicurezza per tutto il personale | Art. 21(g) | Obbligatorio per direttiva; frequenza e metodo sono scelte organizzative |
| 23 | **Policy di crittografia** — policy documentata sugli algoritmi approvati, le lunghezze delle chiavi e il ciclo di vita delle chiavi | Art. 21(h) | Lo scanner verifica il TLS osservabile; la policy di gestione delle chiavi è organizzativa |
| 24 | **Gestione dei log e SIEM** — raccolta centralizzata dei log con retention definita e alerting | Art. 21(b) | Il log di audit della piattaforma copre le proprie operazioni; il SIEM più ampio è organizzativo |
| 25 | **Programma di vulnerability scanning** — scansioni automatiche regolari dell'infrastruttura interna ed esterna | Art. 21(e) | Questa piattaforma copre l'esterno; la scansione interna è organizzativa |
| 26 | **Penetration testing** — test di penetrazione periodico da parte di un terzo qualificato | Art. 21(f) | Frequenza: almeno annuale per le entità essenziali |
| 27 | **Policy di patch management** — processo documentato per il tracciamento dei CVE e l'applicazione delle patch | Art. 21(e) | Complementa la vulnerability scanning; definisce gli SLA per gravità |
| 28 | **Processo di revisione degli accessi** — revisione periodica degli account utente, dei ruoli e dei diritti di accesso | Art. 21(j) | Il RBAC della piattaforma è tecnico; il processo di revisione è organizzativo |
| 29 | **Sicurezza negli acquisti** — requisiti di sicurezza inclusi in gare d'appalto e contratti di fornitura | Art. 21(d) | Si applica a hardware, software e servizi |
| 30 | **Monitoraggio normativo** — processo per tracciare nuove linee guida NIS2, determinazioni ACN e pubblicazioni ENISA | Art. 21(a) | Garantisce che la postura di conformità tenga il passo con gli obblighi in evoluzione |

---

## Riferimenti

- Direttiva NIS2 (UE 2022/2555): https://eur-lex.europa.eu/eli/dir/2022/2555/oj
- D.Lgs 138/2024 (trasposizione italiana): pubblicato in Gazzetta Ufficiale n. 230 del 1 ottobre 2024
- Portale ACN: https://portale.acn.gov.it
- Linee guida tecniche ENISA NIS2: https://www.enisa.europa.eu/publications/nis2-technical-implementation-guidance
- Determina ACN 127434/2026 e 127437/2026: disponibili sul portale ACN
