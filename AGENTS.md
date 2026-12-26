# Repository guidelines

Fächerbagger is a static React 19, TypeScript and Vite PWA showing road
construction sites around Karlsruhe. See [README.md](README.md) for the data
flow and [push-worker/README.md](push-worker/README.md) for notifications.

## Layout

- `src/components/`: UI and component CSS
- `src/hooks/`: browser lifecycle and async React state
- `src/lib/`: domain logic, shared by the app, service worker and scripts
- `src/types/`: domain and WFS types
- `src/sw.ts`: service worker
- `scripts/`: data pipeline, feeds, push setup and sending
- `push-worker/`: Cloudflare Worker with D1 for push subscriptions
- `test/`, `push-worker/test/`: Vitest tests; WFS samples in `test/fixtures/`

## Commands

Use Node.js 24 and npm (`npm ci`).

```sh
npx vitest run test/<name>.test.ts   # one file, while iterating
npm test                             # app and Worker
npm run typecheck
npm run build                        # includes typecheck
```

Before finishing, run the checks relevant to your change. Do not report
completion while one fails; name any you could not run and why.

## Ask first

Only do these when explicitly requested:

- Run `npm run data`. It needs network access and diffs against the committed
  data. If a pipeline change calls for it, say that it was not run.
- Deploy, or touch the remote D1 database. Use local Wrangler and D1 for
  integration tests.

## Code

- UI text is German; code, comments, commits and developer docs are English.
- Strict TypeScript. No `any`; narrow `unknown` at external boundaries.
- Local imports include `.ts`/`.tsx`; type-only imports use `import type`.
- Use full domain names (`constructionSite`, not `item` or `data`), `is`/`has`/
  `show` for booleans, `on...` for callbacks, and capitalized acronyms (`URL`,
  `WFS`). Keep third-party names such as `LngLat`.
- German TRK field names stay in WFS and serialization code.
- Put testable behavior in pure `src/lib/` helpers; components render and wire
  interactions.
- Cover behavior changes with focused tests on small fixtures, never live
  requests.
- Two spaces, double quotes, semicolons, trailing commas. There is no formatter
  or linter, so avoid formatting-only changes.
- Leave unrelated files in a dirty worktree alone.
- Build app URLs from `import.meta.env.BASE_URL` or the service worker scope.
  The site runs under `/faecherbagger/`, and `BASE_PATH` can override that.
- New dependencies must be compatible with EUPL-1.2.

## UI

- Keep copy short and plain, and address visitors as "Sie". State the fact or
  the next step; no filler, em-dash asides or repeated headings.
- Support keyboard operation, visible focus, useful labels, landmarks and live
  regions.
- Use KERN components and tokens; fill gaps with native KERN classes or local
  CSS, not another design system.
- The result list renders either table or cards, chosen by `useResultLayout`
  and paged by `useIncrementalList`. Do not toggle them with CSS `display`,
  which builds every record twice.

## Data

- `ConstructionSite.id` is the `vorgangsnummer`, a string. Never coerce it to a
  number.
- `phase` comes from the source layer, not from today's date.
- Coordinates are `[longitude, latitude]`. Request the WFS in `EPSG:4326` and
  keep `geom` in `propertyName`, or GeoServer omits the geometry.
- Merge features by `vorgangsnummer`, keeping a representative point and the
  full geometry.
- Convert timestamps to Europe/Berlin calendar dates regardless of the machine's
  timezone. `endDate` is nullable.
- Source fields are untrusted: sanitize text and tolerate missing or malformed
  geometry. Unknown categories log a warning and become `other`.
- Keep output order deterministic.
- Never hand-edit `public/data/*.json`, `public/baustellen.xml` or
  `public/baustellen.atom`. Leave them out of ordinary UI and logic changes.
  For pipeline changes, test with fixtures before regenerating, then review the
  diff of every generated file.
- Do not broaden claims about the TRK data license. Preserve attribution and the
  README's note to confirm the terms.

## Map and geometry

- Create the MapLibre instance once and remove it on cleanup. On prop changes,
  update sources and filters, with one `setData` call per source where possible.
- Layer order: notification area, geometries, clusters and points, selection,
  user location.
- Keep the map dynamically imported.
- Shapes live in `baustellen-geometrie.json` and load only with a map
  (`useConstructionSiteGeometries`). Lists, search, sorting and distance use
  `point`. Area matching also uses `extentPoints`, sampled on sites longer than
  300 m.

## Notifications and offline use

- Areas, followed sites and preferences never leave the device. D1 stores
  endpoints, keys, timestamps and `next_push_on`, the date a Safari or Firefox
  device plans its next push for. Never add a location, radius, preference,
  reason, rhythm or date history.
- Preferences live in IndexedDB because the service worker cannot read
  `localStorage`.
- Put notification rules in the pure `src/lib/notification-*.ts` and
  `push-*.ts` helpers, not in `src/sw.ts` or `scripts/send-push.ts`, which have
  no tests.
- Watched areas are a union by `kind`. `coerceNotificationArea` reads old
  records without a `kind` as circles; keep that working.
- Data JSON is cached network-first. Changes to cache names, messages, sync tags
  or push handling must preserve offline startup and refresh.

## Push Worker and secrets

- Validate request bodies and origins, authenticate admin endpoints and use
  parameterized queries.
- Never log or commit endpoints, subscription keys, VAPID private keys, admin
  tokens or local secret files. Pass credentials through environment variables,
  GitHub secrets or Wrangler secrets.
- A schema change needs a new file in `push-worker/migrations/` plus matching
  `schema.sql`, types and queries. Migrations are additive; never edit an
  applied one.
- Deploy only through `deploy-push-worker.yml`. A bare `wrangler deploy` skips
  migrations and secrets.
