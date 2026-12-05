# Caches, rate limits and queues

Sharing a cache between preview and production looks harmless and is not: a
preview can flush keys, poison cached values with a different schema, or use up
production rate-limit buckets.

## Isolation options (best first)

1. **Separate nonprod instance** used by every non-production environment.
   On serverless Redis (Upstash and similar) an idle database costs little or
   nothing; set a monthly budget cap and enable eviction on it.
2. **Key prefix per environment and branch**, e.g. `${ENV}:${BRANCH}:`, applied
   in the one helper that creates the client, plus a TTL (for example 7 days) on
   every preview key. Rate-limit libraries usually take a `prefix` option.
3. Local: a Redis container; for REST-style clients (Upstash), an HTTP emulator
   in front of local Redis (for example `serverless-redis-http`) with a dummy token.

Prefixes alone still share capacity and `FLUSHALL`. Use them in addition to a
separate instance when you can, not instead of one.

## Upstash specifics

- Two client types: REST (`UPSTASH_REDIS_REST_URL` + token) and Redis protocol
  (`REDIS_URL` with `rediss://`). Scope each variable per environment on the host.
- Creating a database and setting a budget can be done from the Upstash CLI or
  API; changing host env vars for Preview only is non-production and can proceed
  after telling the user, Production scope needs explicit approval.
- QStash: run the local dev server for local work (`npx @upstash/qstash-cli dev`);
  previews must not publish to endpoints served by production.

## Queues and background jobs (BullMQ, Celery, Sidekiq, Inngest, Trigger.dev)

- A preview worker connected to the production queue will process production
  jobs with preview code. Separate the broker (or the queue names) per environment.
- Hosted workflow services have environments or branch environments; give
  previews their own and their own signing key.

## Verify

- Preview's cache host differs from production's, or every preview key carries
  the prefix (inspect with `SCAN 0 MATCH <prefix>* COUNT 100` on nonprod only).
- Production rate-limit counters do not move when you hammer a preview.
