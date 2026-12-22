# route-ready-viz

Web page element that shows which vans in a fleet could be electric today, based on how far they drive.

**Status:** Prototype · **Authority:** `NONE` · **Owner:** UNKNOWN

![Animated diagram in 3 steps: 1 a file lists the trip distances of every van, 2 the rule: 95 of 100 trips are 300 km or less, 3 vans that pass are shown as ready](docs/assets/how-it-works.svg)

<details><summary>The steps as text</summary><ol><li>A file lists the trip distances of every van</li><li>The rule: 95 of 100 trips are 300 km or less</li><li>Vans that pass are shown as ready</li></ol></details>

## In 30 seconds

- **What:** a chart and a card for every van, built from one JSON file.
- **Why it matters:** fleet managers see at once where to start with electric vans.
- **What it is not:** it plans no routes and knows no charging stops. The repo describes its sample data as simulated.

## Agent card

```yaml
repo: VoltiaSK/route-ready-viz
status: Prototype
authority: NONE
visibility: public
canonical_repo: VoltiaSK/route-ready-viz
stack: [Vite, React 18, TypeScript]
entrypoints:
  - src/App.tsx
  - src/webComponents/index.ts
run: npm run dev
test: none, only npm run lint
deploy: static files from npm run build, hosting UNKNOWN
merge_to_default_deploys: unknown
config: [vite.config.ts, vercel.json]
consumes: [a JSON file with trip distances per van]
produces: [web page, web component fleet-visualization]
ask_first:
  - changing the 300 km limit; it changes every result
  - renaming the element or its data-url attribute; other pages may use them
never:
  - commit real number plates or customer data; this repo is public
  - present the 92 percent figure as a measured result
read_next:
  - docs/EMBEDDING.md
  - src/utils/dataFetcher.ts
```

## Quick start

You need Node.js and npm. Commands come from `package.json`. They were not run for this README.

```bash
npm install
npm run dev
npm run lint
npm run build                 # writes dist/, with fleet-visualization.js
```

Then copy the whole `dist/` folder, because the script loads files from `assets/` next to it. Place the element on a page, as in [the embedding guide](docs/EMBEDDING.md):

```html
<script type="module" src="fleet-visualization.js"></script>
<fleet-visualization data-url="/fleetData.json"></fleet-visualization>
```

What a merge to `main` causes is UNKNOWN from this repo.

## Key concepts

- **EV ready:** a van counts as ready if 95 of 100 trips are 300 km or shorter. `isVehicleEVReady` in [`dataFetcher.ts`](src/utils/dataFetcher.ts)
- **Data format:** ten fields per van, all distances in km. [`VehicleData.ts`](src/types/VehicleData.ts)
- **Web component:** works on any page, because its styles are kept apart. [`FleetVisualizationElement.ts`](src/webComponents/FleetVisualizationElement.ts)

## Repo structure

```text
├── src/
│   ├── components/        Chart, van cards, filters
│   ├── hooks/             Loading and filtering
│   ├── utils/             EV ready rule, sample data makers
│   ├── types/             Data format
│   └── webComponents/     The element for other pages
├── public/                Sample data
├── docs/EMBEDDING.md      How to embed, JSON format
└── dist/                  Built files
```

## Where it fits in the Wattiva ecosystem

A demo from Voltia, a company for electric fleets. It belongs to the fleet advice side, next to the Wattiva products for smart charging, and shares no code with them.

```mermaid
flowchart LR
  DATA["Trip data of a fleet"] --> SELF["route-ready-viz"]
  SELF --> PAGE["Any web page"]
  classDef self fill:#5B21B6,color:#fff
  class SELF self
```

| Repo | Direction | Contract | Evidence |
|---|---|---|---|
| none | none | Works alone, input is a JSON file | `src/types/VehicleData.ts` |

## Open TODOs

| Action | Size | Source |
|---|---|---|
| Calculate the share of routes from the data; it is a fixed demo value | M | `src/utils/dataFetcher.ts:179` |
| Let the page set the 300 km limit | S | `src/utils/dataFetcher.ts:148` |
| Remove debug messages from the browser console | S | `src/hooks/useFleetData.ts` |

## Roadmap

**Now:** nothing in progress found (0 open issues, 0 open pull requests).

**Next:** nothing documented.

**Later:** nothing documented.

<sub>Verified against 3bffddf on 2026-12-22.</sub>
