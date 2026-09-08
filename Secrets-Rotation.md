# Secrets Rotation

## Required Secrets

| Secret | Location | Purpose | Recommended rotation |
|---|---|---|---|
| `JWT_SECRET` | `.env` | Signs access and refresh tokens | Every 90 days |
| `DATA_ENCRYPTION_KEY` | `.env` | Encrypts MFA seeds, notification credentials and leaked-secret evidence at rest | Every 180 days — **read the procedure below first** |
| `NIS2_APP_PASSWORD` | `.env` | The NOSUPERUSER runtime database role that makes RLS bind | Every 180 days |
| `REDIS_PASSWORD` | `.env` | Redis authentication (broker + rate-limit counters) | As needed |
| `POSTGRES_PASSWORD` | `.env` | PostgreSQL authentication | Every 180 days |
| `JWT_PRIVATE_KEY` | `.env` | RS256 JWT signing key (if RS256 is used) | Every 180 days |
| `SMTP_PASSWORD` | `.env` | SMTP relay authentication | As needed |

Also rotate after any team member departure and after any suspected or confirmed credential exposure.

---

## Generating Strong Secrets

```bash
# 256-bit random secret (recommended for JWT_SECRET, DATA_ENCRYPTION_KEY)
openssl rand -hex 32

# Base64-encoded random secret (alternative)
openssl rand -base64 32

# Python
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

Secrets must be at least 32 characters of random data. Do not use human-memorable strings, dictionary words, or derivations of public information.

---

## Rotation Procedures

### JWT_SECRET

**Impact**: all existing access tokens and refresh tokens become invalid immediately. All users are signed out.

```bash
# 1. Generate a new secret
NEW_SECRET=$(openssl rand -hex 32)

# 2. Update .env
sed -i "s/^JWT_SECRET=.*/JWT_SECRET=$NEW_SECRET/" .env

# 3. Restart the API and Celery worker (they read JWT_SECRET at startup)
docker compose -f infra/docker/docker-compose.prod.yml restart api worker

# 4. Verify the API is healthy
curl -s https://nis2.example.com/api/v1/health
```

There is no dual-key grace period. Rotation invalidates all sessions simultaneously.

### DATA_ENCRYPTION_KEY

**This is the one rotation that can lose data if performed naively.**

`DATA_ENCRYPTION_KEY` encrypts, at rest, every TOTP/MFA seed, every notification
channel credential, and the leaked-secret evidence attached to findings.
Replacing it without re-encrypting leaves all of those unreadable — and until
2.6.16 the failure was silent: the decrypt path returned the ciphertext instead
of raising, so the only symptom was every MFA-enrolled user finding that their
codes no longer matched.

Rotate through an overlap, not a cliff:

```bash
# 1. Old key becomes the fallback; new key becomes current.
OLD_KEY=$(grep '^DATA_ENCRYPTION_KEY=' .env | cut -d= -f2-)
NEW_KEY=$(openssl rand -base64 32)
sed -i "s|^DATA_ENCRYPTION_KEY=.*|DATA_ENCRYPTION_KEY=$NEW_KEY|" .env
echo "DATA_ENCRYPTION_KEY_PREVIOUS=$OLD_KEY" >> .env

# 2. Restart so both keys are accepted for reading. New writes use the new key.
docker compose -f infra/docker/docker-compose.prod.yml up -d api celery-worker

# 3. Check what would move, then move it.
make reencrypt-dry-run
make reencrypt

# 4. Remove the fallback and restart. Anything missed now fails loudly.
sed -i '/^DATA_ENCRYPTION_KEY_PREVIOUS=/d' .env
docker compose -f infra/docker/docker-compose.prod.yml up -d api celery-worker
```

**Impact**: none, if the sequence is followed — no user is logged out and no MFA
enrolment is lost. Skipping step 3 loses every MFA enrolment and every stored
channel credential.

**Grace period**: as long as `DATA_ENCRYPTION_KEY_PREVIOUS` remains set. Remove
it once step 3 reports zero unreadable values.

See [[Secrets-Rotation]] in the repository (`docs/guide/secrets-rotation.md`) for
the canonical version of this procedure.

### POSTGRES_PASSWORD

**Impact**: requires a coordinated update of both PostgreSQL and the application. There is a brief window of downtime.

```bash
# 1. Change the password in PostgreSQL
docker compose -f infra/docker/docker-compose.prod.yml exec postgres \
  psql -U nis2 -c "ALTER USER nis2 PASSWORD '<new-password>';"

# 2. Update .env (DATABASE_URL, DATABASE_URL_SYNC, POSTGRES_PASSWORD)
# Edit .env manually or use sed for each line

# 3. Restart the API and worker
docker compose -f infra/docker/docker-compose.prod.yml restart api worker
```

### RS256 Private Key (JWT_PRIVATE_KEY)

**Impact**: all existing tokens signed with the old key become invalid. The old public key must remain in the JWKS endpoint briefly if third-party systems cache it.

```bash
# 1. Generate a new keypair
openssl genpkey -algorithm RSA -out new_private.pem -pkeyopt rsa_keygen_bits:2048
openssl rsa -pubout -in new_private.pem -out new_public.pem

# 2. Update JWT_PRIVATE_KEY and JWT_PUBLIC_KEY in .env

# 3. Restart the API
docker compose -f infra/docker/docker-compose.prod.yml restart api
```

Third-party systems that cache the JWKS response may fail to verify new tokens until their cache expires. If this is a concern, keep both keys in the JWKS response for one cache TTL period before removing the old one.

---

## Security Checklist

Before going to production:

- [ ] `.env` is in `.gitignore` and not committed to version control
- [ ] All secrets are at least 32 characters of random data
- [ ] `JWT_SECRET` and `DATA_ENCRYPTION_KEY` are different values
- [ ] `DATA_ENCRYPTION_KEY` is backed up somewhere the database backup is not — losing it makes every encrypted column unreadable, and no restore brings it back
- [ ] Production secrets differ from development defaults and from any CI/CD placeholder values
- [ ] `.env` file permissions are restricted: `chmod 600 .env`
- [ ] Secrets are not written to application logs

After a team member departure:
- [ ] `JWT_SECRET` rotated (invalidates any tokens they may have held)
- [ ] `POSTGRES_PASSWORD` rotated if they had database access
- [ ] Any API keys they created have been revoked under **Settings > API Keys**

---

## Production Recommendations

**Use a secrets manager** where infrastructure allows. Options:
- HashiCorp Vault: inject secrets as environment variables into containers
- AWS Secrets Manager or GCP Secret Manager: retrieve at container startup
- Docker secrets (Swarm mode) or Kubernetes secrets

**Set rotation reminders** in your team calendar. A 90-day rotation schedule means three reminders per year for JWT and session secrets.

**Audit `.env` access**. On a single-server deployment, restrict read permissions to the user that runs Docker:
```bash
chmod 600 .env
chown <docker-user>:<docker-group> .env
```

**Do not log secrets**. Verify your logging configuration does not include environment variable dumps, full HTTP request bodies (which may contain passwords), or stack traces that include secret values.
