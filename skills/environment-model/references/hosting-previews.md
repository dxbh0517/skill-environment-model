# Preview environments per host

What matters for isolation: how variables are scoped per environment, whether
previews are protected, and how preview resources get cleaned up.

| Host | Env scoping | Preview protection | Notes |
| --- | --- | --- | --- |
| Vercel | Development / Preview / Production, plus per-branch Preview values and (paid) custom environments | Vercel Authentication or password; bypass token for automation | env changes reach only new deployments; system vars `VERCEL_ENV`, `VERCEL_TARGET_ENV`, `VERCEL_GIT_COMMIT_REF`, `VERCEL_BRANCH_URL` |
| Netlify | deploy contexts: `production`, `deploy-preview`, `branch-deploy`, `dev`, per-branch | site password / SSO (plan dependent) | `CONTEXT`, `DEPLOY_PRIME_URL`, `BRANCH`; context-specific values in UI or `netlify.toml` `[context.*]` |
| Cloudflare Workers/Pages | `[env.<name>]` in wrangler config; Pages has Production and Preview | Cloudflare Access in front of preview hostnames | bindings (D1, KV, R2) are per environment; check every binding, not only vars |
| Fly.io | one app per environment (`app-staging`, `app-pr-123`) | private networking / no public IP | review apps via a GitHub Action that creates and destroys apps; secrets per app |
| Render | preview environments (Blueprint) or PR previews | not public by default on some plans | `IS_PULL_REQUEST`, `RENDER_GIT_BRANCH`; preview databases from Blueprint `previews` settings |
| Railway | environments per PR | — | each environment copies services; check variable references point inside the environment |
| Container/VPS | compose project per branch, or none | reverse proxy auth | most teams skip previews here; use staging instead |

## Rules that apply everywhere

- One variable shared by Production and Preview is a finding; split it.
- A preview's public base URL must come from the host's per-deployment variable,
  not a hard-coded production URL (auth callbacks, emails, OG URLs, CORS).
- Turn on preview protection when previews hold any real data, and give
  automated tests the host's bypass mechanism rather than turning protection off.
- Cleanup: deleting a preview deployment does not always delete what it
  created elsewhere (database branches, buckets, queues). Tie cleanup to the
  git branch or PR closing, or run a scheduled sweeper.
