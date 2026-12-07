---
title: "SCIMAP for GeoLibre"
excerpt: "SCIMAP sediment risk and Network Index connectivity running entirely in the web browser, as a plugin for GeoLibre."
collection: portfolio
---

**[Project page](https://simreaney.github.io/SCIMAP-GeoLibre/)** · [Source on GitHub](https://github.com/simreaney/SCIMAP-GeoLibre)

This is a plugin for [GeoLibre](https://geolibre.app) that brings [SCIMAP](/portfolio/scimap/) catchment risk mapping into the web browser. It adds a SCIMAP menu with two panels:

- **SCIMAP Sediment**: fine sediment and diffuse pollution risk from a DEM, a land cover map and a rainfall map.
- **Network Index**: hydrological connectivity from a DEM alone, with the Percentage Downslope Saturated Length (PDSL) available as an alternative algorithm.

Nothing is sent to a server and no GIS software needs installing. Everything runs on the user's own computer, in a Web Worker. WhiteboxTools, compiled to WebAssembly, does the hydrology. The SCIMAP calculations are a TypeScript port of the Python core of the [SCIMAP Toolkit for QGIS](/portfolio/scimap-qgis/), checked against it with parity tests.

## How it works

1. Remove depressions from the DEM, then compute slope, flow accumulation and flow direction, and extract the stream network.
2. Resample the rainfall and land cover onto the DEM grid if needed.
3. Calculate the **erosion risk** from stream power, scaled by the land cover risk weight. The weights default to the standard SCIMAP values, with an editable table that maps CEH Land Cover Map classes to SCIMAP classes.
4. Calculate **connectivity** with the Network Index flow-path trace, in which each cell takes the minimum topographic wetness index along its path to the channel, or with PDSL.
5. Route the connected risk through the catchment and dilute it by the rainfall-weighted contributing area, giving the **in-stream risk concentration** along the river network.

Results are added straight to the map as Cloud-Optimised GeoTIFF and GeoJSON layers, using the same colour ramps as the SCIMAP web application. Because the WebAssembly toolset uses least-cost breaching of depressions, the results are close to, but not bit-identical with, those from the QGIS plugin.
