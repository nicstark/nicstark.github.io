# nicstark.github.io

Nic Stark's GitHub Pages user site, served at https://nicstark.github.io/. A static collection of standalone pages: old data-viz coursework (2017 to 2020) and, since 2026-11, map stories published from other projects.

## Stack

Plain static HTML, CSS and JS. No build step, no tests, no CI. Each page loads its libraries from a vendored copy in the repo or from a CDN.

| path | what it is | loads from the network |
|---|---|---|
| `st-catherine-caves/` | St. Catherine cave likelihood story map (Leaflet 1.9.4, data in `data/*.json`, images in `img/`). The only page under active work. | `cdnjs.cloudflare.com` (Leaflet), `fonts.googleapis.com` / `fonts.gstatic.com` |
| `311.html` + `sketch.js` | NYC 311 noise complaints (Mapbox GL 0.42) | `api.mapbox.com`, `data.cityofnewyork.us`, Google Fonts |
| `vu.html`, `pips.html`, `js/script.js`, `data.json` | Visualizing Uncertainty project, PIPS dashboard (d3) | `d3js.org`, `use.typekit.net` |
| `topo/` | Lake St. Catherine contour map (d3 v3 + topojson) | `d3js.org` |
| `fh/` | Family history (p5.js) | none |
| `Prototype/`, `TanglefootPrototype/` | Leaflet image-tile prototypes | none (vendored Leaflet) |
| `index.html` | Bare link list to `311.html` and `vu.html` | none |

The root `package.json` and `topo/package.json` are leftovers from 2017 to 2020 (the scripts point at files that no longer exist). Don't run `npm install`; nothing needs it.

## Run and check

```
python3 -m http.server 8000        # from the repo root, then open http://localhost:8000/st-catherine-caves/
```

Serve over HTTP rather than opening files directly, so `fetch()` of the JSON works. To check a page visually in a cloud session, use the pre-installed Playwright/Chromium against the local server. In a Limited-network environment Leaflet will not load unless `cdnjs.cloudflare.com` is allowed, and the cave map will render without a map.

## Deploy

GitHub Pages builds from `master` at the repo root. Pushing to `master` publishes within a minute or two. There is no staging. Work on a branch and open a PR; merging to `master` is publishing.

## Conventions

- One project per top-level folder, with its own `index.html` and relative paths (`data/`, `img/`), so it works at `nicstark.github.io/<folder>/`.
- Planned next: the Rutland County falls and gorge map from `nicstark/lidar-explorer` in `rutland-falls/`. Don't name a folder `lidar-explorer`: that repo has its own Pages site at `nicstark.github.io/lidar-explorer/`, and a folder here with the same name would collide with it.
- Ask Nic before pushing anything to `master`. For map stories, confirm with Nic which landowner and private-land details may be published (see the lidar-explorer CLAUDE.md for the current rules).
- Commit messages: `<Project>: <what changed>`, for example `Cave map: section jump buttons`.
- Keep images phone-safe (the cave map is read on phones). Commit generated data and images; this repo is the published copy, not the source pipeline.

## Gotchas

- The cave map's data and images were generated outside this repo; there is no generator script here. Edit `st-catherine-caves/index.html` directly for UI changes, and ask Nic where the generator lives before changing data.
- The repo is about 190 MB checked out: large CSVs in `assets/` (up to 28 MB), committed `topo/node_modules/`, shapefiles and a geodatabase in `topo/`, zips and `.exe` files in `fh/` and the root. Don't add more large binaries; don't `git add -A` blindly.
- `sketch.js` holds a Mapbox public token (`pk.`). It is meant to be public, but should be URL-restricted in the Mapbox account.
- No secrets are needed to work on this repo.

## Writing style for anything Nic reads

No em dashes. Avoid "it's X, not Y" constructions.
