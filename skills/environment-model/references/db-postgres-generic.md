# Postgres without built-in branching (and the fallback for unknown providers)

Covers AWS RDS/Aurora, Google Cloud SQL, Azure, self-hosted, Render, Railway,
Fly Postgres, DigitalOcean, Crunchy, Aiven and anything `detect-stack.sh`
labels `remote-other`.

## Layout

| Need | Do |
| --- | --- |
| Isolate nonprod from prod | a separate **instance** for nonprod if affordable; otherwise a separate **database and role** on the same server, where the nonprod role has no privileges on the production database |
| Previews | one database per preview (`app_pr_<n>`) created by the deploy pipeline from a template database, or one shared `app_preview` database |
| Staging | separate database (or instance) restored from an anonymised dump on a schedule |
| Local | local container (project-bootstrap) |

Per-preview databases on a shared server:

```sql
-- template refreshed by migrations + seed after each merge
CREATE DATABASE app_pr_123 TEMPLATE app_preview_template OWNER app_preview;
-- on branch delete / PR close
DROP DATABASE IF EXISTS app_pr_123;
```

`CREATE DATABASE ... TEMPLATE` needs no open connections to the template.
Run it from CI or a deploy hook with a role that can only create databases
named `app_pr_%` (wrap it in a SECURITY DEFINER function if needed).

## Unknown provider checklist

1. Can it make another database or instance? (Almost always yes.)
2. Can roles be restricted per database? Use that, not shared superuser credentials.
3. Does it have snapshots or PITR? Record the window; it is not an off-site backup.
4. Is network access restricted (IP allow-list, private network)? Previews from
   a serverless host usually need public access with TLS; prefer a separate
   instance for that rather than opening production.

## Verify

- `SELECT current_database(), current_user;` from a preview (through a debug
  route or a one-off command) shows the preview database and role.
- The nonprod role cannot connect to the production database (`\c prod` fails).
