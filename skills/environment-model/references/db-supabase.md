# Supabase

## Options

| Option | Plan | Data in previews | Notes |
| --- | --- | --- | --- |
| **Separate nonprod project** | free (projects pause after inactivity) | whatever you seed | cheapest; previews share one nonprod database |
| **Branching** (GitHub integration) | paid | schema from migrations + `supabase/seed.sql`, **no production data** | each branch is a separate instance billed while it runs |
| Local stack (`supabase start`) | free | seed | full local Postgres, Auth, Storage, Studio in Docker |

Supabase branching does not copy production rows, which makes it a good fit
for the schema-only preview policy by default.

## Layout

- Production project: only production keys (`service_role` especially) live in
  the host's production environment.
- Nonprod: either branches or one `nonprod` project. Preview and local use its
  `anon` and `service_role` keys, never production's.
- Migrations live in `supabase/migrations`; `supabase db diff` generates them;
  `supabase db push` applies them. Never `db push` to production from a laptop:
  run it from the release pipeline (release-flow).

## Auth and URLs

- Add preview URL patterns to Auth → URL configuration (redirect allow-list)
  of the **nonprod** project only. Do not add wildcard preview URLs to
  production's allow-list.
- Email: point nonprod Auth SMTP at a sandbox or leave the built-in limited
  sender; never the production SMTP credentials.

## Storage

Separate buckets per project. If previews must read production public assets,
read through the public CDN URL, never with production keys.

## Verify

- The preview's `SUPABASE_URL` host differs from production's project ref.
- `service_role` for production exists only in the production environment of the host.
- `supabase/seed.sql` produces a usable app (log in, main flow).
