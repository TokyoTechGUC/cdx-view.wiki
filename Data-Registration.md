# Researcher Registration Workflow

Datasets are ingested through the `registry` CLI (`registry/register.py`), wrapped by `just db-*` shortcuts.
If you don't have `just` installed, you can replace `just` with `docker compose -f docker-compose.yml --env-file .env`.

`just db-*` commands run against **production** by default.
Prefix any command with `dev` (e.g. `just dev db-list-datasets`) to run the same command against your local dev stack instead.

## 1. Initialize the database (once)

Creates the SQLite database file and its schema (`projects`, `datasets`, `variable_stats` tables) if it doesn't already exist. 

```bash
just db-init
```

## 2. Create, List and Delete a project

Datasets are grouped into projects.
Therefore, a project needs to be created before registering a dataset.

```bash
just db-create-project --title "My Project" --description "..."
just db-list-projects
just db-delete-project --id "id"
```

Note the project's `id` from the output.
As the datasets are registered under a project, you'll need to use this `id` when registering each dataset.

The list of registered projects will be displayed on the front page of the application.
![Interface of the Front Page](images/UI1.png)

## 3. Register, List, Edit and Delete a dataset

Datasets can be registered using the following commands.

```bash
just db-register-dataset \
  --name "My Dataset" \
  --description "..." \
  --file-path "/path/to/file.nc" \
  --project-id <project-id> \
  --variables T2 U10 \
  --model wrf
```

`--file-path` is relative to `STORAGE_DIR` (the shared storage volume mounted into the registry/server containers).
For example, if `STORAGE_DIR='/nas/cdx-view/datasets/'`, to register the dataset at `'/nas/cdx-view/datasets/project1/xxx.nc'`, pass `--file-path project1/xxx.nc`.

The following options are available:

### Dataset metadata

These options are dataset-specific metadata.

| Flag | Required | Description |
| ---- | -------- | ----------- |
| `--name` | Yes | Display name shown in the client UI. |
| `--project-id` | Yes | The project to register this dataset under (see step 2). |
| `--description` | No | Free-text description, shown in the client UI. |
| `--background` | No | Flag (no value). Marks the dataset as a background layer. |

### Per-variable display metadata

Options related to variable-specific metadata.

| Flag | Required | Description |
| ---- | -------- | ----------- |
| `--colormap` | No | Colormap per variable, as one or more `VAR=VALUE` pairs. `VALUE` is either a named colormap (e.g. `T2=plasma`) or, for categorical data, a JSON dict mapping category values to RGBA (e.g. `lc='{"1":[34,139,34,255],"2":[70,130,180,255]}'`).|
| `--long-name` | No | Sets the `long_name` recorded for a variable, as one or more `VAR=TEXT` pairs (e.g. `--long-name T2="2 meter temperature"`). Takes precedence over the source's CF `long_name` attribute when both are present. |

### Preprocessing options

Options that control how the registry CLI reads and transforms the source file before it's stored — normalizing dimension names, assigning a CRS, applying model-specific corrections, and computing the per-variable stats that get written to the database.

The registry CLI takes one of two paths, depending on the file format and the `--rewrite`/`--no-rewrite` flag:
- **Rewrite path** (`--rewrite`, the default for NetCDF and Zarr): runs the full preprocessing pipeline over the source and writes the result as a new, normalized copy. COG never goes through this path.
- **In-place path** (`--no-rewrite`, the default for COG): skips preprocessing entirely and just validates that the source is already in the shape the viewer expects. NetCDF has no in-place path; it's always converted to a new Zarr.

| Flag | Required | Description |
| ---- | -------- | ----------- |
| `--rewrite` / `--no-rewrite` | No | Zarr only — chooses whether to write a normalized copy (default/`--rewrite`) or validate and register the source in place (`--no-rewrite`). Rejected for `.nc` (`--no-rewrite`; `.nc` is always converted to Zarr) and for COG (`--rewrite`; COG is never rewritten). |
| `--variables` | Yes | Data variables to keep. For NetCDF/Zarr, one or more variable names to extract; other variables are dropped. For COG, exactly one name, used as the label for the single band. Required and applied in every path, regardless of `--rewrite`/`--no-rewrite`. |
| `--model` | No | Name of a model-specific preprocessing step, run before the generic checks in [What your input file must satisfy](#what-your-input-file-must-satisfy). Currently only `wrf` is supported. Only valid for the rewrite path. |
| `--crs` | No | CRS to assign when the source file doesn't declare one — accepts anything [`rioxarray.write_crs`](https://github.com/corteva/rioxarray) understands (EPSG code, PROJ string, or WKT). Only valid for the rewrite path. |
| `--time-slice` | No | Restrict the time dimension. One value `END` keeps the first `END` steps (e.g. `--time-slice 24`). Two or three values are `START END [STEP]`. Only valid for the rewrite path. |

Datasets can be listed, edited and deleted through the following commands.

```bash
just db-list-datasets [--project-id <project-id>]
just db-edit-dataset --id <dataset-id> --description "new description"
just db-delete-dataset --id <dataset-id>
```

---

## What your input file must satisfy

Requirements differ by input format.

### NetCDF & Zarr

To be registerable, the source NetCDF or Zarr file must have:

1. **A recognised spatial dim pair** — see table below. Registration renames to `x`/`y` automatically.
2. **A 1D rectilinear grid.** Curvilinear 2D coordinates (e.g. raw WRF) need a projection step first — this is what `--model wrf` does.
3. **A CRS.** Either declared in the source file, set by model-specific preprocessing, or provided with `--crs`. Without one, tiles silently render at the wrong location.
4. **2D or 3D variables.** After `--variables` filtering, each kept variable must be `(y, x)` or `(time, y, x)`.

Time is **optional** — datasets without a time dimension are accepted, and the time slider is hidden in the viewer.

#### Recognised dimension names

| Target | Accepted source names |
| ------ | --------------------------------------------------------------- |
| `y`    | `y`, `lat`, `latitude`, `LAT`, `LATITUDE`, `Lat`, `Latitude`    |
| `x`    | `x`, `lon`, `longitude`, `LON`, `LONGITUDE`, `Lon`, `Longitude` |
| `time` | `time`, `Time`, `TIME` (optional) |

If your source uses a different name (`XLONG`/`XLAT`, `west_east`/`south_north`, `valid_time`, …), rename it in the source file or apply a projection step first.

#### CRS values

`--crs` accepts any string [`rioxarray.write_crs`](https://github.com/corteva/rioxarray) understands:

- EPSG codes: `EPSG:4326`, `EPSG:3857`
- PROJ strings: `"+proj=lcc +lat_1=30 +lat_2=60 ..."`
- WKT (read from a file for long WKT: `--crs "$(cat my.wkt)"`)

If the source already has a CRS, `--crs` is ignored.

### COG (GeoTIFF)

To be registerable, the source file must be:

1. **A valid Cloud-Optimized GeoTIFF.** Validated on registration. Use `registry/scripts/convert_to_cog.py` to convert one first, e.g. `python scripts/convert_to_cog.py input.tif` (writes `input.cog.tif` next to it; pass `--bounds` to clip first).
2. **Single-band.** Multi-band COGs are rejected.
3. **Carrying its own CRS.** COG input must already declare a CRS.
4. **Selected with exactly one variable.** `--variables` takes exactly one name for a COG, used as the label for its single band.

COG has no time dimension and is never preprocessed or rewritten, so `--time-slice`, `--model`, and `--rewrite` are all rejected. 
Dimension names need no normalization either — `rioxarray` reads `x`/`y` directly off the GeoTIFF, so the recognised dimension names table above doesn't apply.
