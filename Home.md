# cdx-view

cdx-view is a web application for sharing geospatial climate data (such as Weather Research and Forecast (WRF) output) with non-expert users.
The application comes with a CLI (`registry`) tool to automate the preprocessing and registration workflow.

## How it works

1. **Ingestion** — the `registry` CLI preprocesses a NetCDF/Zarr/COG file into a suitable formats and records its metadata in a shared SQLite database.
2. **Serving** — a [FastAPI](https://github.com/fastapi/fastapi) server (`server`, powered by [titiler-xarray](https://github.com/developmentseed/titiler-xarray)) reads that database and slices the Zarr data into Web Mercator map tiles on demand.
3. **Display** — a [SvelteKit](https://github.com/sveltejs/kit) client (`client`) renders an OpenStreetMap base layer with the dataset tiles overlaid via [MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js).

## Components

| Component | What it is |
|---|---|
| `client` | [Svelte 5](https://github.com/sveltejs/svelte) / [SvelteKit](https://github.com/sveltejs/kit) frontend, [MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js) map rendering |
| `server` | [FastAPI](https://github.com/fastapi/fastapi) backend ([titiler-xarray](https://github.com/developmentseed/titiler-xarray)) serving dataset metadata and map tiles |
| `registry` | CLI tool for preprocessing and registering datasets |

## Wiki pages

- **[Deployment](Deployment)** — how to stand up a production instance behind Apache
- **[Data Registration](Data-Registration)** — how to get a dataset into the catalog and viewable in the app
