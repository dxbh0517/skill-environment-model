# Getting realistic data into non-production safely

## Decide what is sensitive

Go table by table and classify each column: **direct identifier** (email, name,
phone, address, IP), **secret** (password hash, token, API key, OAuth token,
TOTP seed), **quasi-identifier** (birth date, postcode, free text), **business
data**, **safe** (ids, enums, timestamps). Store the classification in the repo
(`scripts/anonymise.sql` comments or a YAML map) so new columns get reviewed.

## Approaches

| Approach | Fidelity | Effort | Use when |
| --- | --- | --- | --- |
| Seed script with fake data | low–medium | low | default for previews and local |
| Schema-only branch + seed | low–medium | low | provider supports schema-only branches |
| Scrubbed copy (SQL UPDATEs on a copy) | high | medium | staging, performance work |
| Subset + scrub (only N recent accounts) | high | high | large databases |
| Synthetic generator matching distributions | medium–high | high | regulated data |

## Scrubbed copy pattern

1. Restore or branch production into an isolated `scrubbed` database that no
   preview can reach yet.
2. Run the anonymisation script in one transaction:

```sql
BEGIN;
UPDATE users SET
  email = 'user' || id || '@example.invalid',
  name  = 'User ' || id,
  phone = NULL,
  password_hash = '<hash of a known dev password>';
DELETE FROM sessions; DELETE FROM verification_tokens; DELETE FROM api_keys;
UPDATE accounts SET access_token = NULL, refresh_token = NULL, id_token = NULL;
UPDATE orders SET shipping_address = 'Redacted';
TRUNCATE audit_log, email_outbox;
COMMIT;
```

3. Run a verification query that fails the job if any real-looking value is
   left (for example, any email not ending in `@example.invalid`).
4. Only then let previews, staging or developers branch from `scrubbed`.

Run this as a scheduled job in a place that already holds production
credentials (the host, or a protected CI job), never on a developer machine.

## Things people forget

- Session and token tables (log-in as a real user from a preview).
- Webhook and email outboxes (a worker in preview sends them).
- Third-party ids (Stripe customer ids work only with live keys, but they are
  still personal data).
- Uploaded files referenced by URL from rows (point them at placeholders).
- Search indexes and caches built from production data.
