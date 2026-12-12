# Vegetation Coverage Analytics

Vegetation coverage analytics plugin (Module 5) for the Aerial Analytics Platform. Given a vegetation mask, either derived from the input image with an RGB index (like the Module 4 plugin) or read from a mask file a Module 4 run produced, it quantifies how much of the area is vegetation, classifies that coverage, splits the image into a zonation grid, and compares coverage between plots.

Written in Rust with pure calculation functions and `Result`-based errors. I/O is confined to the file-reading and artifact-writing edges.

- **Plugin ID:** `vegetation-coverage-analytics`
- **Category:** `vegetation`
- **Runtime:** Rust binary (`bin/main`)
- **Platform module:** Module 5

[![Rust](https://img.shields.io/badge/Rust-2021-8B0000?style=for-the-badge&logo=rust&logoColor=white)](https://rust-lang.org/)
[![GeoJSON](https://img.shields.io/badge/GeoJSON-artifacts-D2691E?style=for-the-badge&logo=json&logoColor=white)](https://geojson.org/)
[![Module 5](https://img.shields.io/badge/Module-5-8B0000?style=for-the-badge&logo=leaflet&logoColor=white)](https://github.com/Lambdasz/Aerial-Analytics-Platform)
[![Release](https://img.shields.io/github/v/release/Lambdasz/Aerial-Plugin-Vegetation-Coverage-Analytics?style=for-the-badge&color=D2691E&label=release)](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Coverage-Analytics/releases)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-8B0000?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](LICENSE.md)

## Table of Contents

<!-- prettier-ignore-start -->
<!-- TOC -->
* [Vegetation Coverage Analytics](#vegetation-coverage-analytics)
  * [Table of Contents](#table-of-contents)
  * [Project Structure](#project-structure)
  * [Build](#build)
  * [Run](#run)
  * [Pipeline](#pipeline)
  * [Tests](#tests)
  * [Documentation](#documentation)
  * [Sibling Plugins](#sibling-plugins)
  * [Copyright & License](#copyright--license)
  * [Contributors](#contributors)
<!-- TOC -->
<!-- prettier-ignore-end -->

## Project Structure

| File                    | Purpose                                                                                                                                                                         |
| :---------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `plugin.yaml`           | Unified contract: plugin identity, binary runtime (`bin/main`), timeout, parameters, input rules, metrics and artifacts, and sample payload/result fixtures                      |
| `Cargo.toml`            | Rust package (binary `main`)                                                                                                                                                    |
| `src/lib.rs`            | Pure pipeline (index, threshold, coverage, zonation, plots, GeoJSON) plus the I/O edges                                                                                         |
| `src/contract_check.rs` | Pure input checks shared by the RGB plugins (identical copy in each): payload parameters against the embedded `plugin.yaml`, and rejection of JPEGs whose picture is incomplete  |
| `src/main.rs`           | Entrypoint (`--healthcheck`, `--input`/`--output`)                                                                                                                              |
| `testdata/`             | JPEG fixtures for the contract check                                                                                                                                             |

## Build

### Linux / macOS

```bash
cargo build --release
mkdir -p bin
cp target/release/main bin/
```

### Windows (PowerShell)

```powershell
cargo build --release
if (!(Test-Path bin)) { New-Item -ItemType Directory bin }
Copy-Item target\release\main.exe bin\
```

## Run

```bash
# Healthcheck: prints a healthy JSON and exits 0/1
./bin/main --healthcheck

# Analysis: YAML payload in, YAML result out
./bin/main --input <payload.yaml> --output <result.yaml>
```

On a failure the plugin writes `status: "failure"` and exits 1.

## Pipeline

1. **Mask acquisition.** `mask_source = "auto"` (default) computes ExG/ExR/VARI and thresholds it (the threshold defaults per index). `mask_source = "file"` reads a Module 4 vegetation mask PNG (`mask_path`); white pixels are vegetation. When `mask_source` is omitted, `"file"` is selected if `mask_path` is given, otherwise `"auto"`.
2. **Georeferencing.** The GSD comes from `gsd_m`, else from altitude plus a 35 mm-equivalent focal length, else from altitude with an assumed 60° horizontal field of view. Image bounds come from the AOI, else from the GPS point plus the GSD. Without a GSD the run still reports percentages, with a `warning` status and no area metrics.
3. **Coverage.** Counts vegetation pixels over the whole mask, or only inside the AOI.
4. **Classification.** `low` when coverage is at or below `low_threshold`, `medium` up to `medium_threshold`, otherwise `high`.
5. **Zonation.** A `grid_size × grid_size` grid with integer boundaries (no pixels lost on uneven dimensions), written as a GeoJSON polygon layer with per-cell coverage and class.
6. **Plots.** Each `plots` entry (`{"plot_id": "...", "polygon": [[lon, lat], ...]}`) is rasterised by pixel centre with a ray-casting test; coverage, area and class are reported per plot. `compare_plots` then returns the average, the highest and the lowest plot, and a full ranking.
7. **Artifacts.** `coverage_zonation` (GeoJSON), `plot_coverage` (GeoJSON, when plots are given) and `vegetation_mask` (PNG echo of the mask used), each with georeferenced bounds when available.

## Tests

```bash
cargo test
cargo fmt --check
cargo clippy --all-targets -- -D warnings
```

## Documentation

```bash
cargo doc --no-deps --document-private-items --open
```

- `--no-deps` skips external crates for a faster build.
- `--document-private-items` includes private helpers and structs.
- Output is written to `target/doc/vegetation_coverage/index.html`.

## Sibling Plugins

- [RGB Vegetation Detection](https://github.com/Lambdasz/Aerial-Plugin-RGB-Vegetation-Detection)
- [RGB Land-Cover Classification](https://github.com/Lambdasz/Aerial-Plugin-RGB-Landcover-Classification)
- [Vegetation Condition Analysis](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Condition-Analysis)
- [Tree Detection](https://github.com/Lambdasz/Aerial-Plugin-Tree-Detection)
- [Plugin Template](https://github.com/Lambdasz/Aerial-Plugin-Template)

## Copyright & License

Copyright © 2026 Lambdaz.

This plugin is licensed under the GNU General Public License v3.0 or later. See [LICENSE.md](LICENSE.md).

## Contributors

<p>
  <a href="https://github.com/muhammadzaini213" title="muhammadzaini213"><img src="https://avatars.githubusercontent.com/u/163093916?s=64&v=4" width="48" height="48" alt="muhammadzaini213"></a>
</p>

Everyone who contributed to this plugin is listed in its [contributors graph](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Coverage-Analytics/graphs/contributors). Platform-wide credits are in the [organization profile](https://github.com/Lambdasz) and the [platform repository](https://github.com/Lambdasz/Aerial-Analytics-Platform/graphs/contributors).
