# API Reference

The REST API is available at `http://localhost:8000` (development) or `https://<DOMAIN>/api` (production). All routes are prefixed with `/api/v1/`.

Interactive documentation:
- Swagger UI: `/docs`
- ReDoc: `/redoc`
- OpenAPI JSON: `/openapi.json`

---

## Authentication

Two authentication paths are accepted on protected routes:

**Cookie session (web client)**
Set by `POST /auth/login` or `POST /auth/register`. State-changing requests must include the `csrf_token` cookie value as the `X-CSRF-Token` header (double-submit CSRF pattern).

**Bearer token (SDK / CLI)**
`Authorization: Bearer <jwt>` header. The access token from any login response can be used directly.

Read-only endpoints on scans, findings, and assets also accept a long-lived **API key**:
`Authorization: Bearer nis2_<key>`

Mutation endpoints (POST, PATCH, DELETE) always require a session — the audit log records the acting user identity.

---

## Authentication Endpoints

| Method | Path | Description | Auth required |
|---|---|---|---|
| POST | `/api/v1/auth/register` | Register a new user and create an organisation. Returns access and refresh tokens (also set as httpOnly cookies) | No |
| POST | `/api/v1/auth/login` | Obtain access and refresh tokens | No |
| POST | `/api/v1/auth/refresh` | Rotate the access token using the refresh token cookie. Refresh tokens are single-use; reusing one revokes the entire token family | No |
| POST | `/api/v1/auth/logout` | Clear cookies and revoke the refresh token | Yes |
| GET | `/api/v1/auth/me` | Get current user profile | Yes |
| PATCH | `/api/v1/auth/me` | Update profile (name, locale, avatar). Does not accept password fields | Yes |
| POST | `/api/v1/auth/change-password` | Change password. Verifies `current_password`, hashes `new_password`, invalidates all other sessions. Rate-limited: 5/min/IP | Yes |
| POST | `/api/v1/auth/forgot-password` | Start the email-based reset flow. Always returns 204 (no user enumeration). Rate-limited: 5/min/IP | No |
| POST | `/api/v1/auth/reset-password` | Complete the reset with a single-use token and new password. Rate-limited: 10/min/IP | No |
| POST | `/api/v1/auth/switch-org` | Switch active organisation. Body: `{"organization_id": "<uuid>"}`. Mints fresh tokens for the new org | Yes |
| POST | `/api/v1/auth/totp/setup` | Start TOTP setup. Returns a TOTP provisioning URI and QR code | Yes |
| POST | `/api/v1/auth/totp/verify` | Verify a TOTP code during setup or login | Yes / No |
| POST | `/api/v1/auth/totp/disable` | Disable TOTP. Requires a valid current TOTP code | Yes |
| GET | `/.well-known/jwks.json` | JWKS public key endpoint (RS256 only) | No |

### Register request body

```json
{
  "email": "user@example.com",
  "password": "StrongPassword1!",
  "full_name": "Jane Smith",
  "org_name": "Acme Corp"
}
```

### Login request body

```json
{
  "email": "user@example.com",
  "password": "StrongPassword1!",
  "totp_code": "123456"
}
```

`totp_code` is required only when TOTP is enabled for the account.

---

## Scans

| Method | Path | Description | Auth |
|---|---|---|---|
| GET | `/api/v1/scans` | List scans. Filterable by `status`. Paginated (`skip`, `limit`) | Session or API key |
| POST | `/api/v1/scans` | Create and queue a scan | Session |
| GET | `/api/v1/scans/{scan_id}` | Get scan details and current status | Session or API key |
| DELETE | `/api/v1/scans/{scan_id}` | Delete a scan and its findings. Admin only | Session |
| GET | `/api/v1/scans/{scan_id}/results` | List raw scan results. Paginated | Session or API key |
| GET | `/api/v1/scans/{scan_id}/findings` | List findings for a scan. Paginated | Session or API key |
| POST | `/api/v1/scans/{scan_id}/cancel` | Cancel a pending or running scan | Session |
| GET | `/api/v1/scans/{scan_id}/compare/{other_id}` | Compare two scans: score delta, new/resolved/persistent findings | Session or API key |

### Create scan request body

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

## Findings

| Method | Path | Description | Auth |
|---|---|---|---|
| GET | `/api/v1/findings` | List all findings. Filterable by `severity`, `status`, `category`. Paginated | Session or API key |
| GET | `/api/v1/findings/stats` | Finding counts grouped by severity and status | Session or API key |
| GET | `/api/v1/findings/{finding_id}` | Get finding detail | Session or API key |
| PATCH | `/api/v1/findings/{finding_id}` | Update finding status or resolution note | Session |
| POST | `/api/v1/findings/bulk-update` | Update status for multiple findings in one request | Session |

### Update finding request body

```json
{
  "status": "acknowledged",
  "resolution_note": "Accepted as known risk — internal host not externally reachable"
}
```

Valid status values: `open`, `acknowledged`, `in_progress`, `resolved`, `accepted_risk`.

---

## Assets

| Method | Path | Description | Auth |
|---|---|---|---|
| GET | `/api/v1/assets` | List assets. Paginated | Session or API key |
| POST | `/api/v1/assets` | Create an asset | Session |
| GET | `/api/v1/assets/{asset_id}` | Get asset detail | Session or API key |
| PATCH | `/api/v1/assets/{asset_id}` | Update an asset | Session |
| DELETE | `/api/v1/assets/{asset_id}` | Delete an asset | Session |

### Create asset request body

```json
{
  "name": "Corporate website",
  "target_type": "domain",
  "target_value": "example.com",
  "tags": ["web", "external"]
}
```

Valid `target_type` values: `domain`, `ip`, `cidr`.

---

## Reports

| Method | Path | Description | Auth |
|---|---|---|---|
| POST | `/api/v1/reports/generate` | Queue report generation. Returns a task ID | Session |
| GET | `/api/v1/reports/status/{task_id}` | Poll report generation status | Session |
| GET | `/api/v1/reports/download/{task_id}` | Download the generated report file | Session |

### Generate report request body

```json
{
  "scan_id": "<uuid>",
  "format": "pdf"
}
```

Valid `format` values: `pdf`, `json`, `csv`, `html`, `junit_xml`.

---

## Scheduled Scans

| Method | Path | Description | Auth |
|---|---|---|---|
| GET | `/api/v1/scan-schedules` | List schedules | Session |
| POST | `/api/v1/scan-schedules` | Create a schedule | Session |
| GET | `/api/v1/scan-schedules/{schedule_id}` | Get schedule detail | Session |
| PATCH | `/api/v1/scan-schedules/{schedule_id}` | Update a schedule | Session |
| DELETE | `/api/v1/scan-schedules/{schedule_id}` | Delete a schedule | Session |
| POST | `/api/v1/scan-schedules/{schedule_id}/run-now` | Trigger a schedule immediately | Session |

---

## API Keys

| Method | Path | Description | Auth |
|---|---|---|---|
| GET | `/api/v1/api-keys` | List API keys (hashes only — raw values are never returned) | Session |
| POST | `/api/v1/api-keys` | Create an API key. Raw value shown once in the response | Session |
| DELETE | `/api/v1/api-keys/{key_id}` | Revoke an API key | Session |

### Create API key request body

```json
{
  "name": "CI pipeline key",
  "scopes": ["scan:read", "finding:read", "asset:read"]
}
```

Available scopes: `scan:read`, `scan:write`, `finding:read`, `asset:read`, `report:read`.

---

## Governance

| Method | Path | Description | Auth |
|---|---|---|---|
| GET | `/api/v1/governance/checklist` | List checklist items with status | Session |
| PATCH | `/api/v1/governance/checklist/{item_id}` | Update checklist item status, owner, or evidence | Session |
| GET | `/api/v1/governance/risk-summary` | Risk register summary grouped by NIS2 article | Session |
| POST | `/api/v1/governance/sync-risk` | Sync scanner findings into the risk register | Session |

---

## Vendors

| Method | Path | Description | Auth |
|---|---|---|---|
| GET | `/api/v1/vendors` | List vendors | Session |
| POST | `/api/v1/vendors` | Add a vendor | Session |
| GET | `/api/v1/vendors/{vendor_id}` | Get vendor detail and score | Session |
| PATCH | `/api/v1/vendors/{vendor_id}` | Update a vendor | Session |
| DELETE | `/api/v1/vendors/{vendor_id}` | Delete a vendor | Session |
| GET | `/api/v1/vendors/score-formula` | Return the documented scoring formula and weights | Session |

---

## Incidents

| Method | Path | Description | Auth |
|---|---|---|---|
| GET | `/api/v1/incidents` | List incidents | Session |
| POST | `/api/v1/incidents` | Create an incident | Session |
| GET | `/api/v1/incidents/{incident_id}` | Get incident detail | Session |
| PATCH | `/api/v1/incidents/{incident_id}` | Update an incident | Session |
| DELETE | `/api/v1/incidents/{incident_id}` | Delete an incident | Session |
| POST | `/api/v1/incidents/{incident_id}/early-warning` | Generate CSIRT Early Warning JSON | Session |

---

## Incident Monitor

Read-only view over the Art. 23 incidents, adding the deadline state used by the Incidents dashboard page (24 hour early warning, 72 hour notification, 1 month final report).

| Method | Path | Description | Auth |
|---|---|---|---|
| GET | `/api/v1/incident-monitor` | List incidents with their deadline state and countdowns | Session |
| GET | `/api/v1/incident-monitor/{incident_id}` | Deadline state for one incident | Session |

Use `/incidents` to create or change an incident; this router only reports on them.

---

## Certificates

| Method | Path | Description | Auth |
|---|---|---|---|
| POST | `/api/v1/certificates/check` | Check the TLS certificate of one target | Session, role `admin` or `auditor` |
| POST | `/api/v1/certificates/bulk-check` | Check several targets in one call | Session, role `admin` or `auditor` |
| GET | `/api/v1/certificates/ct-logs` | Certificate Transparency log entries for a domain | Session |

Targets are validated before connection and non-TLS ports are refused.

---

## Organizations and Members

| Method | Path | Description | Auth |
|---|---|---|---|
| POST | `/api/v1/organizations` | Create an organisation | Session |
| GET | `/api/v1/organizations` | List the organisations you belong to | Session |
| GET | `/api/v1/organizations/{org_id}` | Organisation detail | Session |
| PATCH | `/api/v1/organizations/{org_id}` | Update an organisation | Session |
| GET | `/api/v1/organizations/{org_id}/members` | List members | Session |
| POST | `/api/v1/organizations/{org_id}/members` | Invite a member | Session |
| PATCH | `/api/v1/organizations/{org_id}/members/{member_id}` | Change a member's role | Session |
| DELETE | `/api/v1/organizations/{org_id}/members/{member_id}` | Remove a member | Session |

Membership is what scopes every other resource, so these routes decide who can see a scan at all.

---

## Remediation

| Method | Path | Description | Auth |
|---|---|---|---|
| GET | `/api/v1/remediation/playbooks` | List remediation playbooks | Session |
| GET | `/api/v1/remediation/playbooks/{playbook_id}` | Playbook detail | Session |
| GET | `/api/v1/remediation/for-finding/{finding_id}` | The playbook that applies to a finding | Session |
| GET | `/api/v1/remediation/estimate/{scan_id}` | Remediation effort estimate for a scan | Session |
| POST | `/api/v1/remediation/explain` | Explain a finding in prose | Session |

---

## ACN Export (Italy)

| Method | Path | Description | Auth |
|---|---|---|---|
| GET | `/api/v1/acn-export/art18` | Export vendor inventory in ACN Art. 18 format | Session |
| GET | `/api/v1/acn-export/bia` | Export Business Impact Analysis in ACN BIA format | Session |

---

## System

| Method | Path | Description | Auth |
|---|---|---|---|
| GET | `/api/v1/health` | Liveness check. Returns `{"status": "ok"}` | No |
| GET | `/.well-known/security.txt` | Security contact file (RFC 9116) | No |
| GET | `/.well-known/jwks.json` | JWKS public keys (RS256 mode only) | No |

---

## Pagination

List endpoints accept `skip` (offset) and `limit` (page size) query parameters:

```
GET /api/v1/findings?skip=0&limit=50&severity=high
```

Responses include a `total` field for the unfiltered count.

---

## Error Responses

All errors return a JSON body:

```json
{
  "detail": "Reset token is invalid or has expired"
}
```

| Status | Meaning |
|---|---|
| 400 | Bad request — invalid input or business rule violation |
| 401 | Unauthenticated — missing or invalid credentials |
| 403 | Forbidden — authenticated but insufficient role or scope |
| 404 | Resource not found within the current organisation |
| 409 | Conflict — e.g. email already registered |
| 422 | Validation error — request body schema violation |
| 429 | Rate limit exceeded |
| 500 | Internal server error |

---

## SDK Examples

### Python (httpx)

```python
import httpx

BASE = "https://nis2.example.com/api/v1"

# Login and get tokens
resp = httpx.post(f"{BASE}/auth/login", json={
    "email": "user@example.com",
    "password": "StrongPassword1!"
})
token = resp.json()["access_token"]
headers = {"Authorization": f"Bearer {token}"}

# List high-severity findings
findings = httpx.get(f"{BASE}/findings", params={"severity": "high"}, headers=headers)
print(findings.json())
```

### Using an API key

```bash
curl -s \
  -H "Authorization: Bearer nis2_<key>" \
  https://nis2.example.com/api/v1/findings?severity=critical | jq .
```
