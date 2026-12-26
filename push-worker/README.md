# Push Worker

Cloudflare Worker that stores Web Push subscriptions in D1. GitHub Actions reads
them and sends the pushes (`scripts/send-push.ts`), which avoids the Worker's
subrequest limits. The Worker itself sends only the delivery test.

D1 holds endpoints, encryption keys, expiration, timestamps and, for Safari and
Firefox, the date of the next planned push. Areas, followed sites and preferences
stay on the device. Do not add them here.

## Delivery

1. The data pipeline writes `ereignisse.json`, which keeps events for eight days.
2. After the site is deployed, the sender pushes to every device that is due. The
   push names no site or place.
3. The service worker loads the events, matches them against the preferences in
   IndexedDB and shows one summary. Receipts on the device prevent duplicates.

Pushes go out between 09:00 and 21:00 Europe/Berlin, at most one per device every
12 hours. In practice the 16:00 UTC data run sends them; the 04:00 run is too
early.

Browsers treat pushes that show nothing differently, so the push service in the
endpoint decides the mode:

| Browser | Push | No matching event |
| --- | --- | --- |
| Chromium | Daily | Stays silent |
| Safari, Firefox | On the date the device planned | Shows "Keine neuen Meldungen" |

Safari and Firefox drop subscriptions after repeated silent pushes. These devices
report the date of their next start reminder or the end of their chosen interval
(1, 3 or 7 days), whichever comes first. New sites and changes wait for that push.
After each send, the server sets a fallback date one week ahead.

The rules are in [`push-delivery.ts`](../src/lib/push-delivery.ts),
[`push-schedule.ts`](../src/lib/push-schedule.ts) and
[`notification-events.ts`](../src/lib/notification-events.ts).

## Local development

Copy `.dev.vars.example` to `.dev.vars` and fill it in. The delivery test also
needs `VAPID_PRIVATE_KEY` and `VAPID_SUBJECT`; `npm run push:keys` prints a key
pair.

```sh
npm run push:db:init:local
npm run push:dev
```

To use it from the app, set `VITE_PUSH_API_URL` in the root `.env.local` to the
local Worker URL. Localhost origins are always allowed.

## API

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Health check |
| `GET /config` | Public VAPID key |
| `POST /subscriptions` | Create or refresh a subscription |
| `DELETE /subscriptions` | Delete a subscription |
| `POST /subscriptions/status` | Check whether an endpoint is registered |
| `POST /subscriptions/next-push` | Set the next planned push date |
| `POST /subscriptions/rotate` | Replace an endpoint the browser has changed |
| `POST /notifications/test` | Send a test push, at most one per minute |
| `POST /subscriptions/list` | Admin: list subscriptions, `{ "limit": 500, "after": "" }`; pass `nextCursor` as the next `after` |
| `POST /subscriptions/notified` | Admin: record sent pushes |
| `POST /events/claim` | Admin: claim event signatures; the current sender does not use it |

Admin endpoints expect `Authorization: Bearer <ADMIN_TOKEN>`. Send endpoints in
the request body, never in a URL.

## Deployment

Use the **Deploy push worker** workflow. It runs on pushes to `main` that touch
`push-worker/`, or manually:

```sh
gh workflow run deploy-push-worker.yml
```

It applies D1 migrations, deploys the code, sets the Worker secrets and checks
the live service. Do not run `wrangler deploy` by hand; it skips migrations and
secrets. If the app depends on an API change, deploy the Worker first.

For a schema change, add a numbered file to `migrations/` and update `schema.sql`
to match. Never edit an applied migration.

### GitHub configuration

| Kind | Name | Value |
| --- | --- | --- |
| Variable | `PUSH_API_URL` | `https://faecherbagger-push.faecherbagger.workers.dev` |
| Variable | `APP_URL` | `https://maxliesegang.github.io/faecherbagger/` |
| Variable | `VAPID_PUBLIC_KEY` | Public VAPID key |
| Variable | `VAPID_SUBJECT` | Same as `APP_URL` |
| Secret | `VAPID_PRIVATE_KEY` | Private VAPID key |
| Secret | `PUSH_ADMIN_TOKEN` | Admin token, `ADMIN_TOKEN` in the Worker |
| Secret | `CLOUDFLARE_ACCOUNT_ID` | Shown by `npx wrangler whoami` |
| Secret | `CLOUDFLARE_API_TOKEN` | Token from the "Edit Cloudflare Workers" template, plus Account → D1 → Edit |

### First-time setup

1. Run `npx wrangler login`.
2. Run `npx wrangler d1 create faecherbagger-push --jurisdiction eu` and put the
   `database_id` into `wrangler.jsonc`. Jurisdiction cannot be added later.
3. For a different account or site, also change `ALLOWED_ORIGINS` and `APP_URL`
   in `wrangler.jsonc`, and the repository and URLs in
   `scripts/configure-github-push.ts`.
4. Run `npm run push:secrets:setup`. It generates the keys and saves them in the
   git-ignored `push-worker/.production-secrets.local.json`. Keep that file:
   new VAPID keys invalidate every subscription, so the script refuses to
   overwrite it.
5. Run `npm run push:github:setup` to set every variable and secret above except
   the two Cloudflare secrets. Add those with `gh secret set <NAME>`.
6. Run the deployment workflow.

## Privacy operations

Endpoints are pseudonymous identifiers, not anonymous data.

- **Logs:** Invocation logs and traces are off, and query strings are redacted.
  Log only fixed error codes, never exceptions, URLs, bodies, headers or SQL
  values. GitHub Actions logs only counts and status codes, but processes
  subscriptions in memory.
- **Deletion:** The app stores a pending deletion in IndexedDB before
  unsubscribing and retries until the Worker confirms it. Retries go to the
  current API URL, so finish pending deletions before changing it. The sender
  removes endpoints that return 404 or 410.
- **Retention:** The privacy policy states upper limits of 7 days for
  [Workers Logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/)
  and 30 days for
  [D1 recovery history](https://developers.cloudflare.com/d1/reference/time-travel/).
  Deleted rows and old `next_push_on` values can survive in that history. After
  a restore, remove subscriptions that were already deleted before sending again.
- **Planned dates:** Compared with public start dates, `next_push_on` can hint at
  a few sites. Do not keep a history of it.
- **Records:** Document the Cloudflare plan, actual retention, database
  jurisdiction, provider contracts and transfer safeguards. Archive the
  applicable [Cloudflare DPA](https://www.cloudflare.com/cloudflare-customer-dpa/)
  and [terms](https://www.cloudflare.com/terms/), and review
  [GitHub's privacy terms](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

### EU jurisdiction

The production database was created with a Western Europe location hint, which
does not guarantee EU storage. Its jurisdiction has not been verified; check it
in the Cloudflare dashboard. If it is not `eu`, move to a
[new database](https://developers.cloudflare.com/d1/configuration/data-location/):

1. Pause sending and subscription writes. Create a database with
   `--jurisdiction eu`.
2. Export and import all tables, including `d1_migrations` and
   `notified_events`. Keep the export out of the repository, issues, CI logs and
   artifacts.
3. Update the name and ID in `wrangler.jsonc`, the name in the `push:db:*`
   scripts in `package.json` and in `scripts/prepare-push-database.ts`, then run
   the deployment workflow.
4. Test registration, deletion and a test push, then resume. Retire the old
   database and document how long its backups remain. Do not roll back to an old
   snapshot without reapplying later deletions.

An EU database does not make the whole service EU-only. The Worker, GitHub
Actions and browser push services can still process data elsewhere.
