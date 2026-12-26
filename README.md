# Fächerbagger

Current and upcoming road construction sites in the Karlsruhe region, as a map
and a list: <https://maxliesegang.github.io/faecherbagger/>

Unofficial. The data comes from the mobility portal of TechnologieRegion
Karlsruhe (TRK). The name combines *Fächerstadt*, Karlsruhe's nickname, with
*Bagger* (excavator).

- Search and filter all sites, or share a link to a single one.
- Watch places, routes, streets or municipalities and follow individual sites.
- Install it as a PWA. It works offline and can send Web Push notifications;
  watched places stay on the device.
- Subscribe by [RSS](https://maxliesegang.github.io/faecherbagger/baustellen.xml)
  or [Atom](https://maxliesegang.github.io/faecherbagger/baustellen.atom).

## Development

Requires Node.js 24. The generated data is committed, so the app runs without
fetching anything first.

```sh
npm ci
npm run dev
```

| Command | Purpose |
| --- | --- |
| `npm test` | App and Worker tests |
| `npm run typecheck` | Type-check app, scripts and Worker |
| `npm run build` | Type-check and build into `dist/` |
| `npm run preview` | Serve the production build |
| `npm run data` | Fetch the TRK data and regenerate all data files and feeds |
| `npm run feeds` | Regenerate only the feeds from the local JSON |

Conventions and invariants are in [AGENTS.md](AGENTS.md).

## How it works

```
TRK WFS → scripts/fetch-construction-sites.ts → public/data/*.json → React app
          (GitHub Actions, twice daily)          (committed)
```

The browser never queries the WFS. The pipeline fetches the layers for active
and upcoming sites, drops records without a municipality (Alsace), merges the
features of each `vorgangsnummer` into one record, normalizes the fields and
compares the result with the previous run.

| File in `public/` | Contents |
| --- | --- |
| `data/baustellen.json` | One normalized record per site |
| `data/baustellen-geometrie.json` | Map shapes by site ID, loaded when a map opens |
| `data/meta.json` | Fetch time, counts, attribution |
| `data/changes.json` | Sites added, modified or removed since the last run |
| `data/ereignisse.json` | Notification events of the last eight days |
| `baustellen.xml`, `baustellen.atom` | RSS and Atom feeds |

The record format is defined in
[`src/types/construction-site.ts`](src/types/construction-site.ts).

The app uses React, Vite, [KERN UX](https://www.kern-ux.de/) and MapLibre GL.
It calls three public services: OpenFreeMap for map tiles, Photon for address
search and FOSSGIS for routing. None needs an API key or guarantees
availability. When you change a provider, update the attribution and the privacy
policy in [`LegalPage.tsx`](src/components/LegalPage.tsx).

Notifications need the Cloudflare Worker in [`push-worker/`](push-worker/). Its
[README](push-worker/README.md) covers delivery, privacy and operations.

## Deployment

| Workflow | Trigger | Does |
| --- | --- | --- |
| `update-data.yml` | 04:00 and 16:00 UTC, manual | Regenerates and commits the data |
| `deploy.yml` | Push to `main`, successful data update, manual | Publishes to GitHub Pages; sends notifications after a data update |
| `deploy-push-worker.yml` | Push to `main` touching the Worker, manual | Migrates D1 and deploys the Worker |

In the repository settings, set the Pages source to "GitHub Actions".

Build variables are embedded by Vite. For local builds, copy
[`.env.example`](.env.example) to `.env.local`.

| Variable | Purpose |
| --- | --- |
| `VITE_OPERATOR_NAME`, `VITE_OPERATOR_ADDRESS`, `VITE_OPERATOR_EMAIL` | Operator named in the privacy policy, which shows a warning if any is missing. In `.env.local`, write the address in double quotes with `\n` between lines. |
| `VITE_PUSH_API_URL` | Worker URL; without it, notifications are unavailable |
| `BASE_PATH` | URL path of the app, default `/faecherbagger/` |

`deploy.yml` passes only `VITE_PUSH_API_URL`, from the repository variable
`PUSH_API_URL`. Add the operator variables to its build step to publish them.

## Data and license

Source: [TRK Mobilitätsportal](https://mobil.trk.de/geoserver/TBA/ows). The
service reports no fees or access constraints, but that is not a license.
Confirm the formal terms with TRK before publishing, and keep the attribution.

The code is licensed under EUPL-1.2.
