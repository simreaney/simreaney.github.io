---
title: "LISFLOOD-FP for QGIS"
excerpt: "A QGIS plugin that builds, runs and loads the results of the LISFLOOD-FP 2D flood inundation model."
collection: portfolio
---

**[Source on GitHub](https://github.com/simreaney/QGIS-LISFLOOD-FP)**

[LISFLOOD-FP](https://www.seamlesswave.com/) is a raster-based 2D hydraulic model for flood inundation (Bates and De Roo, 2000). This plugin drives it from QGIS. It builds the model deck from your map layers, runs the model with live progress, and loads the results back as styled, georeferenced layers. It has been tested with LISFLOOD-FP 8.1 under both QGIS 3.42 (Qt 5) and QGIS 4.0 (Qt 6).

The plugin does not include LISFLOOD-FP itself. You download the [v8.2 source code from Zenodo](https://doi.org/10.5281/zenodo.13121102), and the plugin compiles the executable for you and registers it.

## Tools

| Algorithm | Purpose |
|---|---|
| Build model | QGIS layers → a complete, runnable model deck |
| Run model | Run an existing `.par` file, with progress and cancellation |
| Simulate | Build and run in one step |
| Load results | Load the output grids as styled layers |
| Build binary | Compile or locate the LISFLOOD-FP executable |

All of them are QGIS Processing algorithms, so they can also be run headlessly with `qgis_process` or chained in the Model Designer.

## What it takes care of

Much of the plugin deals with details that are easy to get wrong when writing a deck by hand:

- **Units.** Discharge is entered in m³/s and converted to the per-metre-width values the model expects, including for hydrographs where the divisor depends on how many cells a boundary spans. Infiltration is entered in mm/hr, like rainfall, and converted.
- **Channel junctions** are detected from the geometry rather than declared. A tributary ending within one cell of another channel is snapped to it, so its inflow is not silently dropped.
- **Settings the chosen solver would ignore.** Some solvers run to completion without applying infiltration and without any warning. The plugin refuses those decks instead.
- **Paths with spaces.** Decks use relative filenames and run from their own folder, so a project inside a folder such as `My Project` still works.
- **Display.** The model writes dry land as zero depth rather than as no-data, so depth grids are given an explicit transparency range.

GPU solvers need a CUDA build of LISFLOOD-FP, which is possible on Linux and Windows but not on macOS. The plugin enables them when the executable reports CUDA support.

For an example of LISFLOOD-FP in use, see our [EGU 2026 talk on channel realignment at Goldrill Beck](/talks/2026-05-07-EGU-Goldrill).
