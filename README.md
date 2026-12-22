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

No login or API key is needed.

## Files

- `reservoir_area.ipynb`: the full analysis in explained sections.
- `outputs/area_storage_fit.csv`: fit statistics per reservoir.
- `outputs/matched_images.csv`: every clear image with its area and reported storage.
- `outputs/fig_*.png|webp`: figures.
- `index.html`, `app.js`, `app.css`, `data/data.js`: the web page.

## Run

```
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace reservoir_area.ipynb
```

The first run reads several thousand Sentinel-2 images over the network and takes a few hours; per-reservoir results are cached in `data/raw/scenes/`.

## Limits

Ice-free months only. Water is detected at 20 m, so a shallow, muddy shoreline can be missed. Reported storage comes from Reclamation's own elevation-capacity tables, so the comparison checks agreement, not absolute truth.
