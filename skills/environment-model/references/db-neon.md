# Neon

Neon branches are copy-on-write clones of a parent branch at a point in time.
Creating one is instant and costs little storage until it diverges, but each
branch that is queried gets its own compute endpoint, which is what you pay for.

## Layout

| Branch | Used by | Settings |
| --- | --- | --- |
| `main` (default) | production only | **protected**; history (restore) window as long as the plan allows |
| `staging` | staging environment | reset from `main` (or from `scrubbed`) on a schedule or before risky migrations |
| `scrubbed` (optional) | parent for previews and dev | refreshed from `main` by a job that runs the anonymisation script |
| `preview/<git-branch>` | one per preview deployment | created and deleted automatically; smallest compute, scale to zero |
| `dev-<name>` | one developer, if not using a local container | branched from `scrubbed` or schema-only |

Neon also offers **schema-only branches** (structure without data). Use them as
the preview parent when there is no anonymised parent and no good seed.

## Protection and restore

- Mark the production branch **protected**: it cannot be deleted or reset, its
  compute cannot be deleted, and the project cannot be deleted while it has one.
  Plans cap how many protected branches a project may have (small numbers on
  lower tiers). A restore of a protected branch creates a protected backup
  branch that counts toward the cap, so you may need to delete old backups
  before a second restore.
- **Child branches of a protected branch get new role passwords.** Anything that
  clones production and reuses the production connection string will fail on
  the child. That is intended. Fetch the child's own connection string.
- The restore window (history retention) is configurable up to the plan's
  maximum and is billed as history storage on paid plans. It applies to all
  branches in the project. For small databases a 7-day window costs very little.
- Point-in-time restore is not a backup: it lives in the same project and
  account. Keep an off-provider logical dump as well (see release-flow).

## Vercel integration (Vercel-managed or Neon-managed)

- The integration can create a `preview/<branch>` Neon branch per preview
  deployment and inject that branch's connection variables into the preview.
- **The "create a branch for each preview" switch may only be settable in the
  dashboard** (Storage → database → Projects → Update connection). Public APIs
  have been observed to accept only project, environments and prefix. Check
  before promising automation; give the user numbered dashboard steps if needed.
- A connection without a prefix writes many variables (`DATABASE_URL`,
  `DATABASE_URL_UNPOOLED`, `PG*`, `POSTGRES_*`, `NEON_PROJECT_ID`). Manual
  variables with the same names collide. Remove or untick the manual ones for
  the environment you are connecting, preview first, production last.
- Turn **Development off** on the connection; local work uses a local
  container or a dev branch, never `vercel env pull` of a real database URL.
- Preview branches inherit the project's default compute settings. A project
  with a fixed 1 CU minimum gives every active preview 1 CU. Set an autoscaling
  range with a small minimum first.
- Preview branches live until their deployment is deleted, which can be months.
  Shorten preview deployment retention, or run a cleanup job (Neon publishes a
  delete-branch GitHub Action; a scheduled `neonctl branches list` + delete of
  branches whose git branch is gone also works).

## Without the integration

```bash
neonctl branches create --project-id <id> --name preview/<branch> --parent <scrubbed-or-main>
neonctl connection-string preview/<branch> --project-id <id> --pooled   # write to a 0600 file, never echo
neonctl branches delete preview/<branch> --project-id <id>
```

Run these from CI or a deploy hook, not from an agent shell that also has
production credentials.

## Verify

- `neonctl branches list --project-id <id>` shows `preview/<branch>` as a child of the intended parent.
- The preview's endpoint id (`ep-...`) differs from production's.
- `protected: true` on the production branch (`neonctl branches get`).

## Free vs paid

The free plan allows a handful of projects and branches and a short restore
window; branching and preview integration work on it. Paid plans add longer
restore windows, more protected branches and IP allow-lists. Check the current
plan page before recommending anything that depends on limits.
