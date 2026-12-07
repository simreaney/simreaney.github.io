---
title: "CAMELS-GB catchments for HBV-Light"
excerpt: "Ready-to-run HBV-Light projects for all 671 catchments in the CAMELS-GB v2 dataset, each split into calibration and validation periods."
collection: portfolio
---

**[Source and data on GitHub](https://github.com/simreaney/CAMELS-2-HBV-Light)**

[HBV-Light](https://www.geo.uzh.ch/en/units/h2k/Services/HBV-Model.html) (Seibert and Vis, 2012) is a version of the HBV catchment model designed for teaching hydrological modelling. This dataset provides ready-to-run HBV-Light input projects for all 671 catchments in Great Britain in the CAMELS-GB v2 dataset (Coxon et al., 2025). Students and researchers can therefore start calibrating a model straight away for almost any gauged catchment in Great Britain, without first preparing the data.

Each project covers the full daily record from 1 October 1970 to 30 September 2022, split 50:50 into a calibration period and a validation period.

CAMELS-GB v2 provides two sets of meteorological data. The CEH-GEAR and CHESS-PE combination matches the original CAMELS-GB method but ends in December 2019. These projects use the HadUK-Grid precipitation and temperature with the hydro-PE evapotranspiration instead, because they span the whole record. The Python script used to build the projects is in the repository's `src` folder.

## Citation

Reaney, S. M. (2022). CAMELS-2-HBV-Light: a set of 671 catchments for HBV-Light based on the CAMELS-GB2 dataset. [github.com/simreaney/CAMELS-2-HBV-Light](https://github.com/simreaney/CAMELS-2-HBV-Light)

Coxon, G. et al. (2025). Catchment boundaries, daily and sub-daily hydrometeorological time series, groundwater level time series and attributes for 671 catchments in Great Britain (CAMELS-GB v2). NERC EDS Environmental Information Data Centre. [doi:10.5285/9a46d428-958f-4ac1-86eb-94eee70c0955](https://doi.org/10.5285/9a46d428-958f-4ac1-86eb-94eee70c0955)

Seibert, J. and Vis, M. J. P. (2012). Teaching hydrological modeling with a user-friendly catchment-runoff-model software package. *Hydrology and Earth System Sciences*, 16, 3315–3325. [doi:10.5194/hess-16-3315-2012](https://doi.org/10.5194/hess-16-3315-2012)
