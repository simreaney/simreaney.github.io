---
title: "ThetaFlow: a Richards equation soil water model"
excerpt: "A 1D and 2D Richards equation simulator for soil water and catchment hydrological dynamics, written for research and teaching, with a QGIS plugin."
collection: portfolio
---

![ThetaFlow banner](/images/portfolio/thetaflow-banner.svg)

**[Source on GitHub](https://github.com/simreaney/thetaFlow)**

ThetaFlow simulates the movement of water through the unsaturated soil. It is designed to be transparent and configurable, for research and teaching, so the README sets out every equation the model solves with a worked example of a single time step.

## The 1D soil column

The core model solves vertical unsaturated flow in a soil profile using:

- the mixed-form **Richards equation**, combining Darcy's law with mass conservation in each layer;
- **van Genuchten–Mualem** functions for water retention and unsaturated hydraulic conductivity;
- **Green–Ampt** infiltration capacity, with infiltration-excess overland flow when rainfall exceeds it;
- a **lateral throughflow** term for soil on slopes;
- forcing from rainfall and potential evapotranspiration.

The numerical scheme is an explicit finite-volume update with adaptive sub-steps to keep it stable. Runs can include a vegetation type with its rooting depth and a porosity profile from an X-ray scanner. They can be driven by a CSV file or directly by [Open-Meteo](https://open-meteo.com/) weather, which combines recent observations with up to 16 days of forecast and needs no API key.

## The 2D catchment model

The spatial module turns every grid cell into a full 1D soil column and routes water between cells. Overland flow uses FD8 multiple-flow-direction routing with Darcy–Weisbach flow velocities and a depression-storage threshold for microtopography, coupled to the soil columns beneath. The results can be exported as animations.

## QGIS plugin

A QGIS Processing plugin runs the 2D model on a DEM from inside QGIS. Soil properties can vary with depth, from horizon rasters or from regression equations. Land cover presets cover UKCEH LCM, ESA WorldCover and CORINE. The weather can come from a CSV file, a QGIS table, values typed into the dialog, or Open-Meteo, at the DEM centroid or interpolated from a grid of points.

For how ThetaFlow compares with SCIMAP and CRUM3, see [A range of model complexity](/portfolio/model-complexity/).
