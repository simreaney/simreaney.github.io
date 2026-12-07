---
title: "SCIMAP Toolkit for QGIS"
excerpt: "A QGIS plugin for SCIMAP diffuse pollution, FIO and flood source-area mapping, with SCIMAP Fitted calibration and shareable offline web dashboards."
collection: portfolio
---

**[User guide](https://simreaney.github.io/SCIMAP-QGIS/)** · [Source on GitHub](https://github.com/simreaney/SCIMAP-QGIS)

The SCIMAP Toolkit brings the [SCIMAP](/portfolio/scimap/) catchment, sediment, faecal indicator organism (FIO), connectivity and flood workflows into QGIS Processing. A guided panel follows the same step-by-step workflow as the SCIMAP web application. It runs on layers you supply, with no bundled national dataset and no server, so it works anywhere in the world.

Hydrology runs in Whitebox Workflows (depression breaching, flow accumulation, stream extraction, watersheds and D-infinity mass flux), so GRASS and SAGA are not needed. The connectivity and SCIMAP indices are written in NumPy, optionally accelerated with Numba.

## Tools

| Tool | Purpose |
|---|---|
| SCIMAP Sediment | Fine sediment and diffuse pollution risk from a DEM, land cover and rainfall |
| SCIMAP FIO | Faecal indicator organism delivery risk |
| Network Index | Hydrological connectivity from a DEM alone |
| SCIMAP Flood | Spatial targeting of nature-based solutions for flood risk |
| Delineate Catchment | Catchment upstream of a pour point, snapped to the channel network |
| Apply Land Cover Risk Weights | Reclassify land cover into SCIMAP risk weights, with tables for CEH LCM 2007 and 2015+, ESA WorldCover or a custom scheme |
| Export and Create Web Dashboard | GeoPackage, KML and Cloud-Optimised GeoTIFF exports, and an offline web page of the results |
| SCIMAP Fitted 1–3 | Calibrate land cover weights against observed water quality and produce ensemble risk maps |

## SCIMAP Fitted

Standard SCIMAP takes its land cover risk weights as an assumption. SCIMAP Fitted infers them from observed water quality, which is worth doing whenever there is monitoring data for the catchment.

1. **Catchment statistics.** Delineate the catchment upstream of every monitoring site, and measure how much of each land cover class it contains and how connected and erodible that ground is.
2. **Calibrate weights.** Draw thousands of candidate weight sets by Latin hypercube sampling. Score each set by how well its predicted risk ranks the sites in the same order as the observations (Spearman rank correlation), with optional cross-validation.
3. **Ensemble risk maps.** Propagate the best weight sets back onto the grid. The "no regrets" maps show, for each cell, the percentage of weight sets that put it in their top tier. A cell that scores highly is worth acting on whichever calibration turns out to be right.

## Web dashboards

**Create Web Dashboard** turns a finished run into a folder that anyone can open by double-clicking `index.html`, with no web server, no internet connection and no GIS software. It contains a 2D map over shaded relief built from your own DEM, a 3D terrain view in which water flows downstream coloured by in-channel risk, charts, and the result data for download.

![The 3D terrain view of a SCIMAP web dashboard](/images/portfolio/scimap-qgis-dashboard-3d.jpg)

Examples: [SCIMAP for Fiji](/portfolio/scimap-fiji/) and [SCIMAP for Selwyn Waihora, New Zealand](/portfolio/scimap-selwyn-waihora/). For a version that runs entirely in the web browser, see [SCIMAP for GeoLibre](/portfolio/scimap-geolibre/).

## Citation

Reaney, S., Lane, S., Heathwaite, A. and Dugdale, L. (2011). Risk-based modelling of diffuse land use impacts from rural landscapes upon salmonid fry abundance. *Ecological Modelling*, 222(4), 1016–1029. [doi:10.1016/j.ecolmodel.2010.08.022](https://doi.org/10.1016/j.ecolmodel.2010.08.022)

Reaney, S. M. (2022). Spatial targeting of nature-based solutions for flood risk management within river catchments. *Journal of Flood Risk Management*, e12803.
