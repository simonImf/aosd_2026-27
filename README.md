# Spatiotemporal Analysis of Bicycle Accidents on Münster's Street Network (2021–2025)

**Course:** Analysis of Spatio-Temporal Data (WiSe 26/27)  
**Author:** Simon Imfeld

## Overview
This repository investigates the spatial, temporal, and infrastructural patterns of police-recorded bicycle accidents in Münster, Germany (2021–2025) along the city's street and cycling network.

### Research Questions
1. **Accident Density & Infrastructure:** Where are the highest accident densities per meter of street, and how do they relate to road type, speed limits, and intersections (e.g., the Ludgeri roundabout)?
2. **Network-Constrained Clustering:** Do bicycle accidents still show significant spatial clustering once the underlying street network geometry is accounted for?
3. **Seasonal & Lighting Shifts:** How do accident hotspots change or shift between seasons (April–September vs. October–March) as well as between daylight and darkness?

## Repository Structure
- [`notebooks/01_data_prep.ipynb`](notebooks/01_data_prep.ipynb) – Loads and filters *Unfallatlas NRW* bicycle accidents (2021–2025), extracts Münster's administrative boundary (BKG VG250) and OSM cycling network (`osmnx`), snaps accidents to street segments (`max_distance = 25 m`) in `EPSG:25832`, and exports the harmonized GeoPackage (`data/processed/muenster_bike_accidents.gpkg`).
- [`notebooks/02_exploratory_analysis.ipynb`](notebooks/02_exploratory_analysis.ipynb) – Exploratory data analysis (temporal, lighting, road-type, speed-limit, and severity plots), QGIS spatial maps, and the planned analytical methodology for subsequent modeling.
- [`images/`](images/) – Exported QGIS maps embedded in the exploratory analysis notebook.
- `pyproject.toml` & `uv.lock` – Python environment specification.

## Data Sources
Raw and processed datasets are excluded from version control (`.gitignore`) due to file size. To reproduce the pipeline, place the raw files under `data/raw/`:
1. **Bicycle Accidents (2021–2025):** *Unfallatlas NRW* ([OpenGeodata NRW](https://www.opengeodata.nrw.de/produkte/transport_verkehr/unfallatlas/)) → `data/raw/nrw_accidents_csv/`
2. **Administrative Boundaries:** BKG VG250 ([BKG Geodatenzentrum](https://gdz.bkg.bund.de/index.php/default/verwaltungsgebiete-1-250-000-stand-01-01-vg250-01-01.html)) → `data/raw/administrative_boundaries/DE_VG250.gpkg`
3. **Street & Cycle Network:** OpenStreetMap, fetched automatically via `osmnx` in `01_data_prep.ipynb`.
4. **Bicycle Counting Stations (planned exposure validation):** *Stadt Münster Open Data* ([Verkehrszählung Fahrradverkehr](https://opendata.stadt-muenster.de/dataset/verkehrsz%C3%A4hlung-fahrradverkehr-tagesaktuelle-daten)).

## Setup
This project uses [`uv`](https://docs.astral.sh/uv/) and Python 3.13+:

```bash
uv sync
uv run jupyter notebook
```
