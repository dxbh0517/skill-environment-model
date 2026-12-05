# SQLite, libSQL/Turso, Cloudflare D1

## SQLite file

- Local: a file in the repo directory, git-ignored (`*.db`, `*.sqlite`). Each
  worktree gets its own file automatically, which is ideal for agents.
- Production on a VM or container: the file lives on a persistent volume. Back
  it up with `sqlite3 app.db ".backup backup.db"` or Litestream, never by
  copying the file while the app writes.
- Previews: usually a fresh file per preview seeded at start.

## Turso / libSQL

- Separate databases per environment; `turso db create preview-<branch> --from-db <seed-db>`
  copies a seed database. Delete on branch removal.
- Tokens are per database. Create a token for the nonprod databases only.

## Cloudflare D1

- Bind a different `database_id` per environment in `wrangler.toml`
  (`[env.preview]`, `[env.production]`). `wrangler dev` uses a local D1 by default.
- Migrations: `wrangler d1 migrations apply <db> --env preview|production`.
  Production apply runs from the release pipeline, after review.
- D1 has Time Travel (point-in-time restore) within a window; export to keep an
  off-provider copy (`wrangler d1 export`).

## Verify

- Preview and production bindings name different database ids.
- No production database token or id in local files.
