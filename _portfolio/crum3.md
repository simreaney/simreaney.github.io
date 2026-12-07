---
title: "CRUM3: the Connectivity of Runoff Model"
excerpt: "A distributed, physically based catchment model that follows rainfall across and through the hillslopes and down the river network."
collection: portfolio
---

The Connectivity of Runoff Model (CRUM3) is a distributed, physically based catchment hydrological model. It is designed to balance the conflicting demands of computational cost, data needs, predictive uncertainty and detailed output. CRUM3 grew out of the CRUM2D model I developed for my PhD at the University of Leeds, which looked at runoff generation and connectivity in semi-arid south-east Spain ([Reaney et al., 2007](/publication/2007-01-01-Use-of-the-Connectivity-of-Runoff-Model-CRUM-to-investigate-the-influence-of-storm-characteristics-on-runoff-generation-and-connectivity-in-semi-arid-areas)). I have since developed it at Durham for temperate catchments in the UK.

CRUM3 sits in the middle of the [range of model complexity](/portfolio/model-complexity/) that I work across, between the risk mapping of [SCIMAP](/portfolio/scimap/) and the soil physics of [ThetaFlow](/portfolio/thetaflow/).

## How the model works

![The structure of CRUM3: weather generation, hillslope processes in every grid cell, and the river channel network](/images/portfolio/crum3-structure.svg)

*Figure 1. The three parts of CRUM3. Weather drives the hillslope processes in every grid cell. Water leaves each cell as overland flow, throughflow or groundwater flow and passes downslope until it reaches the river network, where it is routed to the outlet.*

The model has three parts, joined together on a grid that covers the whole catchment.

1. **Weather.** A stochastic storm generator turns daily rainfall totals into storms with sub-hourly rainfall intensities. The model can instead be driven by observed rainfall series, by UKCP18 climate projections or by gridded rain, temperature and evapotranspiration data.
2. **Hillslope processes.** Each grid cell holds a canopy, a surface depression store, a root or plough layer, a deeper soil store and a groundwater store. Rain is intercepted by the vegetation, infiltrates following Green–Ampt, drains down through the soil and recharges the groundwater. Evapotranspiration follows Penman–Monteith or Priestley–Taylor, and vegetation grows through the season. Snow accumulates and melts with a temperature-index model. Water moves to the downslope cells as overland flow, as throughflow from a perched water table, and as groundwater flow, using FD8 multiple flow directions.
3. **River network.** Cells next to the river drain into individual reaches. Flow is routed down the network with the Muskingum–Cunge method, with channel width, depth and velocity changing with discharge.

The model can also carry conservative tracers and a nitrogen cycle, so it can follow solutes as well as water.

## Following the water

Most catchment models report how much water leaves the catchment, but not where it came from. CRUM3 can release *hydroAgents*: tracked parcels of water that are added wherever rain reaches the ground and that move with the modelled flows ([Reaney, 2008](/publication/2008-01-01-The-use-of-agent-based-modelling-techniques-in-hydrology-determining-the-spatial-and-temporal-origin-of-channel-flow-in-semi-arid-catchments)). Each one records where it started, the path it took, how long it took and where it ended up. Together they show which parts of the landscape are hydrologically connected to the river.

The figures below come from an example run for the Morland catchment in the Eden valley, Cumbria, one of the monitored catchments of the [Eden Demonstration Test Catchment project](/portfolio/TheEdenDTCProject/). The catchment covers 12.6 km² on a 75 m grid with 128 river reaches. The run covers 31 days from the end of July, with 71 mm of rain from the storm generator, and tracks about 167,000 hydroAgents.

![Maps of the Morland catchment: elevation and river network, the share of rain reaching a channel, and the density of flow paths](/images/portfolio/crum3-morland-maps.png)

*Figure 2. (a) Elevation and the modelled river network. (b) The percentage of the rain landing on each cell that reached a river within the run. (c) How many tracked water parcels passed through each cell, on a log scale.*

The cells that deliver most of their rain to the river are not only those beside the channels. Many are hollows and flow lines where water converges, some of them well up the hillslopes. These connected source areas are where land use matters most for water quality.

![Rainfall, discharge at the outlet and the rain entering the river network by pathway over the 31-day run](/images/portfolio/crum3-morland-response.png)

*Figure 3. Rainfall, discharge at the catchment outlet, and the rain from this period entering the river network each day by pathway. The first two days are left out while the model drains from its initial state.*

In this run, the new rain makes up only a small part of each flood peak. Most of the peak flow is water that was already stored in the catchment when the run started. Most of the new rain that does reach the river gets there as throughflow. Overland flow is a small, short-lived part of the response during storms, and groundwater flow adds a slow, steady contribution that grows through the month.

![Bar chart of the fate of the tracked rain at the end of the run](/images/portfolio/crum3-morland-fate.png)

*Figure 4. What happened to the rain that reached the ground, from the fate of every hydroAgent at the end of the run.*

About a quarter of the rain reached a river within the month and another quarter returned to the atmosphere. Nearly half was still stored in the catchment at the end of the run, mostly in the root zone.

## Development

CRUM3 is written in C++, with OpenMP for multi-core runs and optional GPU versions using CUDA and Apple Metal. A Python interface sets the parameters, runs the model and returns the results as pandas data frames, which makes sensitivity analysis, calibration and ensembles straightforward. The model reads and writes ASCII grids and GeoTIFFs and can run on a hexagonal grid as well as a square one.

## Applications and publications

- Lane, S. N., Reaney, S. M. and Heathwaite, A. L. (2009). [Representation of landscape hydrological connectivity using a topographically driven surface flow index](/publication/2009-01-01-Representation-of-landscape-hydrological-connectivity-using-a-topographically-driven-surface-flow-index). *Water Resources Research*, 45. CRUM3 was used to test the Network Index that underpins SCIMAP.
- Reaney, S. M., Bracken, L. J. and Kirkby, M. J. (2014). [The importance of surface controls on overland flow connectivity in semi-arid environments](/publication/2014-01-01-The-importance-of-surface-controls-on-overland-flow-connectivity-in-semi-arid-environments-results-from-a-numerical-experimental-approach). *Hydrological Processes*.
- Neill, A. and Reaney, S. M. (2015). [The value of oxygen-isotope data and multiple discharge records in calibrating CRUM3](/talks/2015-04-01-The-value-of-oxygen-isotope-data-and-multiple-discharge-records-in-calibrating-a-fully-distributed-physically-based-rainfall-runoff-model-CRUM3-to-improve-predictive-capability). EGU General Assembly, Vienna.
- Reaney, S. M. (2008). [The use of agent based modelling techniques in hydrology](/publication/2008-01-01-The-use-of-agent-based-modelling-techniques-in-hydrology-determining-the-spatial-and-temporal-origin-of-channel-flow-in-semi-arid-catchments). *Earth Surface Processes and Landforms*.
- Reaney, S. M., Bracken, L. J. and Kirkby, M. J. (2007). [Use of the Connectivity of Runoff Model (CRUM) to investigate the influence of storm characteristics on runoff generation and connectivity in semi-arid areas](/publication/2007-01-01-Use-of-the-Connectivity-of-Runoff-Model-CRUM-to-investigate-the-influence-of-storm-characteristics-on-runoff-generation-and-connectivity-in-semi-arid-areas). *Hydrological Processes*, 21, 894–906.
