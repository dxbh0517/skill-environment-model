---
name: environment-model
description: Design or repair how a project separates its environments (local, preview, staging, production) so nothing outside production can read or write production data. Maps which database, cache, queue, storage, email, payment and auth settings each environment really uses, then isolates them per provider (database branching, separate instances, key prefixes, sandbox keys) with a preview-data policy (schema-only, anonymised or protected copy) and cleanup of preview resources. Use when the user says "previews use the production database", "set up a database per PR", "separate dev and prod Redis", "do I need staging", "my local env points at prod", "anonymise data for dev", "preview branches are costing money", or asks how environments should be laid out. Not for a full multi-project hosting inventory (infra-audit), secret rotation or env validation (secrets-hygiene), or deploy and rollback mechanics (release-flow).
---

# Environment model

Goal: every environment has its own data and its own credentials, and the
only thing that can touch production data is production code that was
deployed through the release path.

## The model

| Environment | Runs where | Data | Credentials |
| --- | --- | --- | --- |
| **local** | developer machine, agent worktrees | local container or a personal dev branch; fake or scrubbed data | sandbox/test keys only |
| **preview** | one per PR or branch | its own branch/database; schema + seed by default | sandbox keys |
| **staging** (optional) | long-lived, production-like | its own copy, refreshed on a schedule | test-mode keys of real integrations |
| **production** | the live deployment | the real data, protected | live keys, held only by the host |

**The data-flow rule.** Credentials never flow toward less-trusted
environments, and production data flows toward them only after scrubbing. A
laptop, an agent, a preview or a CI job must not be *able* to reach
production, not merely be told not to.

**Who needs staging.** Products with users or revenue: yes, it is where
migrations get rehearsed. Client sites and internal tools: usually preview +
production is enough if rollback is instant. Libraries and CLIs: CI + release.
Ask the user which tier each project is; do not guess from activity alone.

## Workflow

### 1. Detect

```bash
sh <this skill>/scripts/detect-stack.sh [project-dir]     # provider classes only
sh <this skill>/scripts/detect-stack.sh --hosts [dir]     # adds hostnames, never credentials
```

It reports hosting, ORM, cache/queue libraries, auth library, mobile
targets, and which provider each `*_URL` in local env files points at
(`neon`, `supabase`, `local`, ...), plus warnings such as "`.env.local`
points a database variable at a remote host". Read only the references for
what it found:

| Detected | Read |
| --- | --- |
| Neon | [references/db-neon.md](references/db-neon.md) |
| Supabase | [references/db-supabase.md](references/db-supabase.md) |
| PlanetScale (MySQL or Postgres) | [references/db-planetscale.md](references/db-planetscale.md) |
| RDS, Cloud SQL, self-hosted, Render/Railway/Fly Postgres, unknown | [references/db-postgres-generic.md](references/db-postgres-generic.md) |
| SQLite, Turso/libSQL, Cloudflare D1 | [references/db-sqlite.md](references/db-sqlite.md) |
| Upstash, Redis, Valkey, QStash, BullMQ | [references/cache-and-queues.md](references/cache-and-queues.md) |
| Hosting preview environments (any host) | [references/hosting-previews.md](references/hosting-previews.md) |
| Email, payments, webhooks, cron, auth URLs, analytics, mobile | [references/side-effects.md](references/side-effects.md) |
| Copying production data anywhere | [references/data-anonymisation.md](references/data-anonymisation.md) |

### 2. Map what is shared today

Build one table per project before changing anything. Rows are resources,
columns are environments, cells name the actual instance:

```
resource        local            preview          staging   production
database        prod endpoint!   prod endpoint!   -         prod endpoint
redis           -                same as prod!    -         redis-prod
email           real provider!   real provider    -         real provider
auth base URL   localhost        = prod URL!      -         prod URL
```

How to fill it without reading secret values:
- Local files: `detect-stack.sh` classifies hosts.
- Host env vars: list names and target environments (not values). Most hosts
  show which environments each variable applies to; one variable shared by
  Production and Preview is the classic leak.
- Sensitive values you cannot read back: compare *endpoints*, not URLs. List
  the database's branches/endpoints in the provider console or CLI, or add a
  temporary debug route that logs only `new URL(process.env.DATABASE_URL).hostname`.
- Build commands: a build that runs migrations against whatever URL it is
  given will migrate production from a preview if the URL is shared.

Mark every cell where a non-production column names a production resource.
Those are the findings, in this order of severity: writes from local or
agents, writes from previews (including migrations in the build), reads of
production PII in previews, shared caches and rate limits, side effects
(real emails, real charges, production webhooks).

### 3. Choose isolation per resource

| Resource | Preferred isolation | Cheaper fallback |
| --- | --- | --- |
| Postgres with branching (Neon, Supabase branching) | branch per preview, protected production branch | one shared `nonprod` branch for all previews |
| Postgres without branching | separate `nonprod` database/instance; migrations + seed per preview | one shared nonprod database with schema-per-preview |
| SQLite / D1 / Turso | per-preview database file or database | shared preview database |
| Redis / KV | separate nonprod instance | key prefix `<env>:<branch>:` plus TTL on preview keys |
| Queues / workflows | separate nonprod project or dev server locally | prefix topics; never point preview at production consumers |
| Object storage | separate bucket per environment | prefix per environment, never write to the production bucket |
| Email, SMS | local catcher (Mailpit-style) for local and preview | provider sandbox mode |
| Payments | provider test mode everywhere except production | — |

State the cost of each choice. Separate instances are often free at idle on
serverless providers but some bill a minimum; branch-per-preview multiplies
compute if each branch gets its own endpoint. Check the provider reference
and the user's plan; never assume a paid plan.

### 4. Decide the preview data policy

A database branch made from production **is production data**: names,
emails, payment metadata, whatever the app stores. Sharing a preview URL
with a client then shares that data. Pick one explicitly with the user:

1. **Schema-only + seed** (default): branch from an empty or seeded parent,
   run migrations and the seed script. Safe, needs a decent seed.
2. **Anonymised snapshot**: a scheduled job copies production into a
   `scrubbed` parent, runs the anonymisation script, and previews branch
   from that parent. See [references/data-anonymisation.md](references/data-anonymisation.md).
3. **Raw production copy**: only for data with no personal or secret
   content, behind deployment protection, and written down as a decision.

### 5. Apply safely

- Change non-production scopes first (Preview, Development, local files);
  production last, one project at a time.
- Anything that changes a Production-scoped variable, connection or
  integration, or that redeploys production, needs the user's explicit
  go-ahead for that project. Say what will change and how to undo it.
- On most hosts, env var changes only reach **new** deployments; existing
  previews keep old values until redeployed. Plan the production swap as:
  change → immediately redeploy → verify, with no other deploy in between.
- Some settings have no API (for example, some provider integrations only
  expose "branch per preview" in a dashboard). When the API cannot do it,
  write numbered dashboard steps with a verification for each, rather than
  improvising a workaround that touches production.
- Never print connection strings. Pass values to CLIs through files with
  mode 0600 in a private temp directory, and delete them afterwards.

### 6. Lifecycle and cost

- Preview resources must die with the branch: enable the provider's
  automatic cleanup, or add a scheduled job that deletes preview
  branches/databases/keys whose git branch or deployment no longer exists.
- Cap compute for preview branches (smallest size, scale to zero).
- Set TTLs on preview cache keys and short retention on preview logs.
- Record a monthly cost check: number of live preview resources and spend.

### 7. Verify

For each project, with evidence:

- [ ] A fresh preview deploy uses a database host that differs from production's.
- [ ] Local env files contain no remote production hosts (`detect-stack.sh` shows no remote-host warning, or only dev-branch hosts the user confirmed).
- [ ] Production branch/database is protected against deletion or reset where the provider supports it.
- [ ] Preview cache keys and rate-limit buckets are not shared with production.
- [ ] Preview cannot send real email or take real payments.
- [ ] Auth callback/base URLs resolve per environment (log in on a preview works and stays on the preview).
- [ ] Preview resources are deleted when the branch is.

## Hand-offs

- Guards that stop local tools from migrating production, env validation,
  rotation of anything that leaked: **secrets-hygiene**.
- Migrations in the deploy, staging promotion, rollback: **release-flow**.
- Local services and per-worktree databases: **project-bootstrap**.
- Doing this across many projects at once: run **infra-audit** first.
