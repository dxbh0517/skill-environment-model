# PlanetScale

PlanetScale has database branches for schema changes and deploy requests that
apply schema changes online. Data handling differs by product and plan; check
the current docs for whether a branch includes data.

## Layout

- `main` is the production branch with **safe migrations** on, so schema
  changes go through deploy requests rather than direct DDL.
- A `dev` (or per-feature) branch for development and previews. Previews share
  one nonprod branch unless the plan makes per-preview branches affordable.
- Connection credentials (passwords) are per branch and per role. Create a
  read-write password for the nonprod branch only and give previews that one.

## Migrations

- With safe migrations, schema changes are made on a branch and promoted with a
  deploy request, which is itself an expand step. Keep app code compatible with
  both the old and new schema during the window (release-flow).
- If the app uses an ORM migrator (Prisma, Drizzle, Rails), decide whether the
  ORM or PlanetScale deploy requests own schema changes. Not both.

## Free vs paid

There is no permanent free tier at time of writing. For hobby projects a
separate small nonprod database, or a local MySQL/Postgres container for local
and previews, may be the cheaper path. Say so rather than assume a plan.

## Verify

- Preview's host/credentials belong to the nonprod branch (`pscale password list`).
- `main` has safe migrations enabled.
