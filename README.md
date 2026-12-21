# Historic Photo Data Store

Shared static data store and automated sync pipeline for:

- **[timemachine](https://github.com/kevinrose42/timemachine)** — Leaflet-based Historical Photo Time Machine ([live](https://kevinrose42.github.io/timemachine/))
- **[88mphtardis](https://github.com/kevinrose42/88mphtardis)** — Google Maps Historical Photo Explorer ([live](https://kevinrose42.github.io/88mphtardis/))

Published via GitHub Pages at:

```
https://kevinrose42.github.io/historic-photo-data/
```

## Layout

- `data/photos.json` — Geolocated Google Photos albums (Menlo Park & Santa Cruz Public Libraries), synced daily via `scripts/extract_album.py`.
- `data/opensfhistory.json` — Geolocated OpenSFHistory (Western Neighborhoods Project) catalog, synced weekly via `scripts/fetch_opensfhistory.py`.
- `data/alignments.json` & `data/alignments.js` — Past-in-Present Street View homography alignments.
- `assets/alignments/` — Matched Street View and inset images referenced by `data/alignments.json`.
- `data/archives/` — Spatial manifest (`manifest.json`), overview cluster grid (`overview.json`), and 230+ external historical photo archive datasets & shards, synced monthly via `scripts/fetch_archives.py` and `scripts/build_spatial_index.py`.
