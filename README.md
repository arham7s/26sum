# My Travel Diary 2026

An animated map of where 2026 took me. Planes, trains and cars draw each trip from Mumbai, visited states turn yellow, and a railway-station signboard names each stop in English and the local language.

Plain HTML, CSS and JavaScript, with no build step.

## Run it locally

The map outlines are loaded from `states.json`, so open the page through a server, not by double-clicking the file:

```
python3 -m http.server 8000
```

Then go to http://localhost:8000.

## Host it on GitHub Pages

Settings → Pages → Deploy from a branch → `main`, `/ (root)` → Save.

## Change the trips

Everything is in `index.html`, under the comment `The year`:

- `PL` lists the places: name, local-language name, coordinates, state and label position.
- `YEAR.trips` lists the trips: month (January is 0), stops in order, and how each leg was travelled (`plane`, `train` or `car`).

Distances and totals are worked out from these. Distances are straight lines and include the way back.

## Files

- `index.html`: the whole site
- `states.json`: outlines of the Indian states and Sri Lanka

## Map data

Indian state outlines are © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/), taken from [vardhan-maps](https://www.npmjs.com/package/vardhan-maps) and simplified. The Lakshadweep islands are drawn as simple circles. The Sri Lanka outline is from [Natural Earth](https://www.naturalearthdata.com/) (public domain). Boundaries are approximate; this is not an official map.
