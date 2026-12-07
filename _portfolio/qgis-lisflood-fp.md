---
title: "LISFLOOD-FP for QGIS"
excerpt: "A QGIS plugin that builds, runs, emulates and calibrates the LISFLOOD-FP 2D flood inundation model, and loads its results as map layers."
collection: portfolio
---

**[Source on GitHub](https://github.com/simreaney/QGIS-LISFLOOD-FP)**

[LISFLOOD-FP](https://www.seamlesswave.com/) is a raster-based 2D hydraulic model for flood inundation (Bates and De Roo, 2000). This plugin drives it from QGIS. It builds the model deck from your map layers, runs the model with live progress, and loads the results back as styled, georeferenced layers. It can also download terrain and rainfall for a site, train an emulator that predicts flood depth in about a second, turn that emulator into a flood forecast web page, and calibrate the model against an observed flood extent.

The current release is version 0.3. It has been tested with LISFLOOD-FP 8.1 under both QGIS 3.42 (Qt 5) and QGIS 4.0 (Qt 6).

The plugin does not include LISFLOOD-FP itself. You download the [v8.2 source code from Zenodo](https://doi.org/10.5281/zenodo.13121102), and the plugin compiles the executable for you and registers it.

## Tools

Most of the work is done from a panel with Model, Emulator and Calibration tabs. Every step is also a QGIS Processing algorithm, so it can be run headlessly with `qgis_process` or chained in the Model Designer.

| Algorithm | Purpose |
|---|---|
| Build model | QGIS layers → a complete, runnable model deck |
| Download GEM-15 terrain | Google's 15 m terrain model for an area, with gaps filled, ready to use as the DEM |
| Download rainfall | Hourly rainfall from the GEM weather model, for the forecast or a past event |
| Run model | Run an existing `.par` file, with progress and cancellation |
| Simulate | Build and run in one step |
| Load results | Load the output grids as styled layers |
| Build binary | Compile or locate the LISFLOOD-FP executable |
| Train emulator | Run the model over a range of inflows and/or rainfall rates, then fit an emulator |
| Fit emulator | Refit an emulator with another method and compare methods, with no new model runs |
| Predict with emulator | A maximum-depth map for any inflow or rainfall, in about a second |
| Export forecast | Turn a rainfall emulator into a surface-water flood forecast web page |
| Sensitivity test | Run the model over a range of roughness and/or inflow, and calibrate against an observed flood extent |
| Performance | Score a modelled maximum depth against an observed flood extent |

## Terrain and rainfall

- **GEM-15 terrain.** [GEM-15](https://developers.google.com/earth-engine/datasets/catalog/projects_climate-and-sustainability_assets_gem-15_v1) is Google's near-global 15 m elevation model, made from stereo satellite imagery. The plugin reads only the part under the model area, with no account or key, then mosaics, reprojects and gap-fills it. Gaps matter because the model treats a no-data cell as a wall. Google marks GEM-15 as experimental, and its heights are above the EGM96 geoid, which can differ from a national datum by several metres.
- **GEM rainfall.** Hourly rainfall comes from the Global Environmental Multiscale model of Environment and Climate Change Canada, through [Open-Meteo](https://open-meteo.com). It can be the forecast for up to 10 days ahead, or the forecast that was issued for a past event. The model's rainfall input is uniform across the domain, so the GEM cells over the area are averaged.

## Emulator

A LISFLOOD-FP run takes minutes to hours. The emulator runs the model at a set of inflows, rainfall rates or both, fits a curve to every cell's maximum depth, and then predicts the maximum depth for any other inflow or rainfall in about a second.

There are four fitting methods: monotone interpolation (the default), a rating curve, a Gaussian process that also gives an uncertainty map, and a polynomial. The best method varies by site, so the plugin compares them by holding out runs and predicting them from the rest. A cancelled training run resumes without repeating the runs that finished.

## Forecast web page

An emulator trained on rainfall can be exported as a web page that forecasts surface-water flooding for its area, as [ManyFEWS](/portfolio/manyfews/) does for river flooding. When the page opens, it fetches the ensemble rainfall forecast from Open-Meteo, finds each day's heaviest spell of rain, and maps the expected flood depth and the chance of flooding at each spot. The page needs no server, so it can be hosted on GitHub Pages.

## Sensitivity testing and calibration

The sensitivity test runs the model for every combination of a set of roughness values and a set of inflows. Roughness can be the floodplain Manning's n, or a multiplier of all roughness, which keeps a roughness map's pattern while changing its level. The results show the fraction of runs that flood each cell, the range of each cell's maximum depth, and how sensitive the flooded area is to each parameter.

Given an observed maximum flood extent, every run is scored and the runs are ranked by the critical success index or Cohen's kappa, each with an agreement map of hits, false alarms and misses. A new observed extent rescores the runs without running the model again. The same accuracy, precision and bias statistics can score any single result, including an emulator prediction.

## What it takes care of

Much of the plugin deals with details that are easy to get wrong when writing a deck by hand:

- **Units.** Discharge is entered in m³/s and converted to the per-metre-width values the model expects, including for hydrographs where the divisor depends on how many cells a boundary spans. Infiltration is entered in mm/hr, like rainfall, and converted.
- **Channel junctions** are detected from the geometry rather than declared. A tributary ending within one cell of another channel is snapped to it, so its inflow is not silently dropped.
- **Settings the chosen solver would ignore.** Some solvers run to completion without applying infiltration and without any warning. The plugin refuses those decks instead.
- **Paths with spaces.** Decks use relative filenames and run from their own folder, so a project inside a folder such as `My Project` still works.
- **Display.** The model writes dry land as zero depth rather than as no-data, so depth grids are given an explicit transparency range.

GPU solvers need a CUDA build of LISFLOOD-FP, which is possible on Linux and Windows but not on macOS. The plugin enables them when the executable reports CUDA support.

For an example of LISFLOOD-FP in use, see our [EGU 2026 talk on channel realignment at Goldrill Beck](/talks/2026-05-07-EGU-Goldrill).
