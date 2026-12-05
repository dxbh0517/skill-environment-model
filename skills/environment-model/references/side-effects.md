# Side effects that escape an environment

Data isolation is not enough if a preview can still email real users, charge
cards, or receive production webhooks.

| Side effect | Local | Preview | Staging | Production |
| --- | --- | --- | --- | --- |
| Email / SMS | local catcher (Mailpit, MailHog) | sandbox or catcher; never real recipients | provider test mode or allow-listed recipients | real |
| Payments | test mode keys | test mode | test mode | live |
| Inbound webhooks | tunnel to localhost, test-mode endpoint | test-mode endpoint per preview, or none | test-mode endpoint | live endpoint |
| Cron / schedules | off unless invoked | **off** | on, with test integrations | on |
| OAuth apps | dev app with localhost callback | dev app with preview callback pattern | staging app | prod app |
| Analytics / error tracking | off or dev project | separate project or environment tag | separate | prod |
| Feature flags | dev environment | preview environment | staging | prod |
| Object storage | local S3 (MinIO-style) | nonprod bucket | nonprod bucket | prod bucket |
| Push notifications | sandbox / dev certificates | sandbox | sandbox | production |

## Auth base URLs

Libraries such as Better Auth, NextAuth/Auth.js, Clerk and Supabase Auth need
the current origin. Derive it per environment:

```ts
const base =
  process.env.AUTH_URL ??                                   // explicit override
  (process.env.VERCEL_ENV === "preview" && process.env.VERCEL_BRANCH_URL
    ? `https://${process.env.VERCEL_BRANCH_URL}` : undefined) ??
  "http://localhost:3000";
```

Add preview origins to the trusted-origins list of the **nonprod** auth config
only, as a pattern for your preview domain, not `*`.

## Mobile and other clients

Mobile apps, desktop apps and browser extensions bake an API URL into a build.
Map build variants to environments (debug → local or preview API, beta/TestFlight
→ staging, release → production) with build flavours, EAS channels or
`--dart-define`, and make sure a debug build can never be pointed at production
by a stale config file.

## Rate limits in tests

Auth libraries rate-limit sign-up and sign-in by IP. E2E suites against
previews hit those limits and fail in confusing ways. Raise or disable limits
in non-production via config (never by trusting a header the client can send),
or give tests pre-created users.
