# Wyoming reservoirs from space: Sentinel-2 water area against reported storage

Measures the water surface of 15 large Wyoming reservoirs (and Flaming Gorge) in every clear Sentinel-2 image from May to October, 2017 to 2026. It matches each measurement to the storage the U.S. Bureau of Reclamation reported that day, fits an area-to-storage curve for each reservoir, and tests it by predicting each year from the other years.

Project page: https://sandy9687.github.io/projects/wyoming-reservoir-area/

## Results

- 3,232 clear image-days used. Median Spearman correlation of area and storage 0.95; 9 of 15 reservoirs at 0.9 or higher.
- Median left-out-year error 3.3% of each reservoir's record storage (Boysen 1.3%, Keyhole 1.4%).
- Weak fits: Alcova (held near full), Guernsey, Flaming Gorge (noisy areas).
- Checks: area at the fullest image / NHD outline area, median 0.98; MNDWI water / ESA scene-classification water, median 0.99.

## Data (all public)

| Data | Source |
|---|---|
| Sentinel-2 Level-2A, 2017 to 2026 | ESA Copernicus via Microsoft Planetary Computer STAC |
| Daily reservoir storage | U.S. Bureau of Reclamation RISE API |
| Reservoir outlines | USGS National Hydrography Dataset |

Part 1 needs no login or API key.

## Files

- `reservoir_area.ipynb`: the full analysis in explained sections.
- `outputs/area_storage_fit.csv`: fit statistics per reservoir.
- `outputs/matched_images.csv`: every clear image with its area and reported storage.
- `outputs/fig_*.png|webp`: figures.
- `index.html`, `app.js`, `app.css`, `data/data.js`: the web page.

## Part 2: water level without a gauge (`water_level_methods.ipynb`)

Four ways to follow a reservoir's water level without a gauge, each checked against Reclamation's daily elevation at the same 15 reservoirs. Errors are mean absolute differences after one constant per reservoir and method is removed, because each source uses its own height datum.

| Method | Typical level error (median) | Usable observations per reservoir per year |
|---|---|---|
| ICESat-2 laser altimeter (ATL13 v7) | 0.08 m | about 4 |
| SWOT, best quality flag | 0.13 m | about 20 (2024 to 2025) |
| USGS 3DEP lidar survey + Sentinel-2 area | 0.45 m (8 reservoirs scored) | Sentinel-2: about 17 |
| Sentinel-1 radar area | rank correlation with storage 0.82, against 0.95 for Sentinel-2 | about 11 |

- **Lidar.** A lidar survey can't see below the water line of the day it was flown. Where it could be scored, its storage beat the Part 1 gauge-trained curve at 6 of 8 reservoirs. Where the survey was flown with the lake high, as at Pathfinder, lower levels can't be measured.
- **Radar.** Wind on the water often makes it as bright as the land. Radar separates water from land on 59% of dates from April to November and on 12% in winter.
- **ICESat-2.** Its worst case is Guernsey (0.80 m), a narrow reservoir.

Part 2 data and access:

| Data | Source | Login |
|---|---|---|
| USGS 3DEP 1 m elevation tiles and the WESM lidar index (map service, or the WESM GeoPackage if the service is down) | USGS, Amazon S3 | none |
| Sentinel-1 radiometrically terrain-corrected scenes | Microsoft Planetary Computer | none |
| SWOT lake heights (Hydrocron) and the Prior Lake Database | NASA PO.DAAC | NASA Earthdata token |
| ICESat-2 ATL13 v7 | NASA NSIDC via Earthdata | NASA Earthdata token |

The Earthdata token is read from a file outside the repository and is never written to outputs. ICESat-2 passes are cached one line per pass in `data/raw/icesat2_partial.jsonl`, so a stopped run resumes where it left off.

Outputs: `outputs/level_methods_vs_gauge.csv`, `lidar_level_test.csv`, `lidar_area_curves.csv`, `radar_vs_optical.csv`, `s1_track_choice.csv`, `icesat2_passes.csv`, `observations_per_year.csv`, `methods_summary.json`, figures `fig_level_*`, `fig_obs_per_year`, `map_lidar_boysen`. The page reads `data/methods.js` with `methods_app.js`.

## Run

```
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace reservoir_area.ipynb
```

The first run reads several thousand Sentinel-2 images over the network and takes a few hours; per-reservoir results are cached in `data/raw/scenes/`.

## Limits

Ice-free months only. Water is detected at 20 m, so a shallow, muddy shoreline can be missed. Reported storage comes from Reclamation's own elevation-capacity tables, so the comparison checks agreement, not absolute truth.
