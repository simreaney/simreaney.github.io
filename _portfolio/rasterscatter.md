---
title: "Raster Scatter: comparing two rasters in QGIS"
excerpt: "A QGIS plugin that plots one raster against another as a scatter plot, 2D histogram or 3D view, with a fitted regression line."
collection: portfolio
---

**[Source on GitHub](https://github.com/simreaney/rasterScatter)**

Comparing two raster layers cell by cell, for example two connectivity algorithms or a model output against observations, normally means exporting both and plotting them elsewhere. Raster Scatter does it inside QGIS.

![The Raster Scatter dialog comparing two connectivity layers](/images/portfolio/rasterscatter-dialog.png)

Choose two raster layers already loaded in the project. The plugin samples the second raster at the cell centres of the first, reprojecting if the two use different coordinate systems, and plots the paired values as:

- a scatter plot;
- a 2D histogram with square or hexagonal bins;
- a 3D histogram or 3D scatter, which can be rotated with the mouse.

It fits a linear regression and shows the equation and R². The colour ramp, number of bins and legend can all be changed, and the figure can be saved as a PNG. Large rasters are downsampled automatically so the plot stays responsive.

The plots use the Qt Charts library that comes with QGIS, so there is nothing extra to install. The code uses the `qgis.PyQt` imports, so it is ready for QGIS 4 and Qt 6. To install it, download `rasterScatter.zip` from the repository and use *Install from ZIP* in the QGIS plugin manager.
