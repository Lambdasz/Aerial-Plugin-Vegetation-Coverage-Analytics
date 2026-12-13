# Vegetation Coverage Analytics

An Aerial Analytics Platform plugin that measures how much of an image or area is covered by
vegetation, classifies the coverage, splits it into a zonation grid, and compares coverage between
plots. The mask can come from an RGB index or from a vegetation mask PNG produced by the RGB
Vegetation Detection plugin.

- **Plugin ID:** `vegetation-coverage-analytics`
- **Version:** 1.2.3
- **Runtime:** Rust binary (`bin/main`), no Python

## Install

1. Download `vegetation-coverage-analytics-1.2.3-<os>-<arch>.zip` from the
   [release page](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Coverage-Analytics/releases/tag/v1.2.3).
2. In the app, open **Plugin Manager**, choose **Install plugin**, and pick the ZIP.
3. Run the health check; the plugin should report *healthy*.

## What it does

Parameters include `mask_source` (`auto` or `file`), `mask_path`, `method`, `threshold_value`,
`gsd_m`, `grid_size`, `low_threshold`, `medium_threshold` and `plots`.

1. **Mask** — `auto` computes ExG/ExR/VARI and thresholds it; `file` reads a mask PNG (white =
   vegetation).
2. **Coverage** — counts vegetation pixels over the whole mask, or only inside the AOI.
3. **Classification** — `low`, `medium` or `high` from the two thresholds.
4. **Zonation** — a `grid_size × grid_size` grid as a GeoJSON layer with per-cell coverage, ground
   area and class; cells are clipped to the AOI when one is supplied.
5. **Plots** — per-plot coverage, area and class, plus the average, highest, lowest and a ranking.
6. **Artifacts** — `coverage_zonation` and `plot_coverage` GeoJSON, and a `vegetation_mask` RGBA
   PNG echo of the mask used.

Without a GSD the run still reports percentages, with a `warning` status and no area metrics.

## Command line

```bash
./bin/main --healthcheck
./bin/main --input payload.yaml --output result.yaml
```

## Build from source

This repository holds the plugin source used for the release. Build it from an
[Aerial Analytics Platform](https://github.com/Lambdasz/Aerial-Analytics-Platform) checkout: the
crate uses the shared `crates/aap-geo` path dependency and the `plugins:build` script, so a clone of
this repository alone cannot build.

```bash
git clone https://github.com/Lambdasz/Aerial-Analytics-Platform.git
cd Aerial-Analytics-Platform
npm run plugins:build
```

## License

GNU General Public License v3.0 or later. See [LICENSE.md](LICENSE.md).
