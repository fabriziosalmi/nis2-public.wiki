# Governance Checklist

The 30-item governance checklist addresses organisational and process requirements that cannot be verified by automated scanning. It cross-references NIS2 Art. 21 sub-paragraphs and the Italian D.Lgs 138/2024 transposition.

## How to Use It

1. **Assessment**: go through each item and record the current status (`pending`, `in_progress`, `compliant`, `not_applicable`).
2. **Assignment**: assign an owner to each open item — a job role, not a person's name, so it survives organisational changes.
3. **Evidence**: attach document references (policy names, version numbers, board minute dates) in the evidence field.
4. **Review cadence**: review the checklist monthly in a management or security committee meeting. Quarterly at minimum.
5. **Integration**: use `POST /api/v1/governance/sync-risk` to automatically escalate checklist items when the scanner finds open HIGH or CRITICAL findings in the corresponding NIS2 article area.

The checklist is available in the platform under **Governance > Checklist** and via the API at `GET /api/v1/governance/checklist`.

---

## Critical Priority — Legal Exposure and Operational Risk

These items carry the highest legal or operational risk if absent. Address them before anything else.

| # | Item | NIS2 reference | Notes |
|---|---|---|---|
| 1 | **Entity classification** — confirmed whether the organisation is an "Essential" or "Important" entity under D.Lgs 138/2024 | Art. 3 | Determines which obligations apply and by when |
| 2 | **ACN portal registration** — organisation registered on the National Cybersecurity Agency portal | Art. 27 (D.Lgs 138/2024) | Primary formal obligation for Italian entities |
| 3 | **Board responsibility** — governing body has formally assumed cybersecurity responsibility (board minutes, resolution) | Art. 20 | Required: board cannot delegate accountability |
| 4 | **Management training** — governing body members have attended mandatory cybersecurity training | Art. 20 | Training content must cover NIS2 obligations |
| 5 | **MFA on privileged access** — multi-factor authentication active on all remote access (VPN, cloud admin) and privileged accounts | Art. 21(j) | Technical control; can be verified with scanner for public-facing systems |
| 6 | **Offline or immutable backups** — critical data backed up and copy is either offline or immutable (ransomware-resistant) | Art. 21(c) | Backup testing cadence tracked separately in item 19 |
| 7 | **Incident notification procedure** — written procedure specifying who contacts CSIRT Italia within 24 hours and how | Art. 23 | Platform tracks the deadlines; the procedure itself is a governance document |
| 8 | **Asset inventory** — current inventory of hardware, software, and data assets | Art. 21(a) | Foundation for all other risk management measures |
| 9 | **Vulnerability management** — critical patches applied within defined timeframes (recommended: 48–72 hours for critical CVEs) | Art. 21(e) | Scanner surfaces technical exposure; patching process is organisational |
| 10 | **Cybersecurity budget** — dedicated and adequate budget allocated for NIS2 compliance activities | Art. 20 | Board-level decision; documented in budget approval |

---

## High Priority — Core Risk Management Processes

These define the organisation's capacity to manage and respond to cybersecurity risk.

| # | Item | NIS2 reference | Notes |
|---|---|---|---|
| 11 | **Risk assessment** — formal cyber risk analysis conducted on all critical assets | Art. 21(a) | Platform risk register syncs from scanner findings |
| 12 | **Information security policy** — approved master document defining corporate security rules | Art. 21(a) | Must be board-approved and reviewed annually |
| 13 | **Supplier mapping** — list of critical suppliers (MSP, software, cloud, outsourced IT) | Art. 21(d) | Foundation for supply chain risk management |
| 14 | **Supply chain security** — security requirements and incident notification clauses in supplier contracts | Art. 21(d) | Vendor module tracks contract fields and scoring |
| 15 | **Incident response plan** — technical plan for containing and eradicating an attack | Art. 21(b) | Distinct from the notification procedure (item 7) |
| 16 | **Business continuity plan** — procedures to operate (even manually) if IT systems are down | Art. 21(c) | BIA module supports RTO/RPO/MTPD definition |
| 17 | **Disaster recovery plan** — IT system restoration after a disaster, with defined RTO and RPO | Art. 21(c) | Must be tested — testing cadence in item 18 |
| 18 | **DR test** — disaster recovery plan tested at least annually | Art. 21(c) | Evidence: test date, scope, outcomes, gap list |
| 19 | **Backup restoration test** — data restoration tested at least every 6 months | Art. 21(c) | Distinct from backup existence (item 6) |
| 20 | **Least privilege access control** — employees have only the permissions necessary for their role | Art. 21(j) | No universal local admin accounts; access reviews documented |

---

## Medium Priority — Technical and Organisational Hygiene

Necessary for complete NIS2 compliance and for reducing residual risk.

| # | Item | NIS2 reference | Notes |
|---|---|---|---|
| 21 | **Network segmentation** — production/OT networks separated from office and guest networks | Art. 21(e) | Scanner checks external port exposure; internal segmentation is organisational |
| 22 | **Employee training** — ongoing anti-phishing and security awareness programme for all staff | Art. 21(g) | Mandatory by directive; frequency and method are organisational choices |
| 23 | **Cryptography policy** — documented policy on approved algorithms, key lengths, and key lifecycle | Art. 21(h) | Scanner checks observable TLS; key management policy is organisational |
| 24 | **Log management and SIEM** — centralised log collection with defined retention and alerting | Art. 21(b) | Platform audit log covers its own operations; broader SIEM is organisational |
| 25 | **Vulnerability scanning programme** — regular automated scans of internal and external infrastructure | Art. 21(e) | This platform covers external; internal scanning is organisational |
| 26 | **Penetration testing** — periodic penetration test by a qualified third party | Art. 21(f) | Frequency: annually at minimum for essential entities |
| 27 | **Patch management policy** — documented process for tracking CVEs and applying patches | Art. 21(e) | Complements vulnerability scanning; defines SLAs per severity |
| 28 | **Access review process** — periodic review of user accounts, roles, and access rights | Art. 21(j) | Platform RBAC is technical; the review process is organisational |
| 29 | **Security in procurement** — security requirements included in tenders and procurement contracts | Art. 21(d) | Applies to hardware, software, and services |
| 30 | **Legal and regulatory monitoring** — process to track new NIS2 guidance, ACN determinations, and ENISA publications | Art. 21(a) | Ensures compliance posture tracks evolving obligations |

---

## References

- NIS2 Directive (EU 2022/2555): https://eur-lex.europa.eu/eli/dir/2022/2555/oj
- D.Lgs 138/2024 (Italian transposition): published in Gazzetta Ufficiale n. 230 del 1 ottobre 2024
- ACN Portal: https://portale.acn.gov.it
- ENISA NIS2 Technical Implementation Guidance: https://www.enisa.europa.eu/publications/nis2-technical-implementation-guidance
- Determina ACN 127434/2026 and 127437/2026: available on the ACN portal
