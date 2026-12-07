---
title: "A range of model complexity: SCIMAP, CRUM3 and ThetaFlow"
excerpt: "From risk maps to soil physics: how my catchment simulation models span the range of model complexity, and how to choose the right level of detail for the question."
collection: portfolio
---

There is no single right level of complexity for a hydrological model. A more detailed model represents more of the processes, but each process brings parameters to estimate, data to collect and computing time, and more parameters than the data can constrain adds to the uncertainty in the results. A simpler model can be applied quickly over large areas, but it cannot answer questions about timing, volumes or how the processes interact. I build and use models across this range, and choose between them by asking what the model needs to tell us.

![SCIMAP, CRUM3 and ThetaFlow placed along a spectrum of increasing process detail](/images/portfolio/model-complexity.svg)

*Three of my models, from risk-based mapping to soil physics. Each step to the right adds process detail, and with it more parameters, data and computing.*

## SCIMAP: risk-based mapping

[SCIMAP](/portfolio/scimap/) asks where in a catchment diffuse pollution is most likely to come from. For each 5 m cell it combines the risk of that land generating pollution, based on its land cover, with the risk of the cell being hydrologically connected to the river. Connectivity is described by the Network Index, which is calculated from the topography. The risk is then routed down the flow paths to show where it enters the river.

SCIMAP does not simulate time. The maps are time-averaged and the risk is relative, so they rank locations rather than predicting loads. In return, SCIMAP needs only a DEM, land cover and rainfall, is quick to run, and can be applied from small catchments to a whole country. It can also be fitted to observed water quality, which turns the land cover risk weights from assumptions into estimates ([Milledge et al., 2012](/publication/2012-01-01-A-Monte-Carlo-approach-to-the-inverse-problem-of-diffuse-pollution-risk-in-agricultural-catchments)). The same framework has been extended to faecal indicator organisms and to [targeting nature-based solutions for flood risk](/publication/2022-03-22-SCIMAP-Flood).

![SCIMAP erosion risk draped over a 3D terrain model in the SCIMAP Toolkit dashboard](/images/portfolio/scimap-qgis-dashboard-3d.jpg)

*Erosion risk from the [SCIMAP Toolkit for QGIS](/portfolio/scimap-qgis/), draped over the terrain.*

## CRUM3: a distributed process model

[CRUM3](/portfolio/crum3/) simulates how water moves through the catchment over time. Every grid cell has a canopy, a surface store, a root zone, a deeper soil store and groundwater, and passes water downslope as overland flow, throughflow and groundwater flow until it reaches a river network that routes it to the outlet. The model runs at time steps of minutes, for single storms or many years.

This brings answers that SCIMAP cannot give: flood hydrographs, the full water balance, how long each part of the landscape stays connected, and, by tracking parcels of water, which flow paths deliver water to the river. It also needs much more: soil properties, weather series, a mapped river network, and parameters that have to be calibrated against observed flows.

![Maps from a CRUM3 run for the Morland catchment showing elevation, the share of rain reaching a channel, and flow path density](/images/portfolio/crum3-morland-maps.png)

*A CRUM3 run for the Morland catchment in Cumbria, showing where the rain that reached a river came from.*

The two models are linked. [Lane, Reaney and Heathwaite (2009)](/publication/2009-01-01-Representation-of-landscape-hydrological-connectivity-using-a-topographically-driven-surface-flow-index) used CRUM3 to simulate the patterns of hillslope connection to the river through time, and compared them with the static Network Index. The index captured a significant part of the time-averaged pattern of connectivity, which is why the simple calculation in SCIMAP can stand in for the full simulation when the question is about where, rather than when.

## ThetaFlow: soil physics

[ThetaFlow](/portfolio/thetaflow/) solves the Richards equation for water movement through unsaturated soil. Where CRUM3 represents the soil with a few stores, ThetaFlow divides the profile into many layers and calculates the water content and flux in each from the soil's water retention and hydraulic conductivity curves. It runs as a single soil column, or as a 2D grid of columns with water routed between them.

This is the level of detail needed for questions about the soil itself: how infiltration and drainage respond to a layered soil, how soil moisture changes through a drought, or how a soil profile measured with an X-ray scanner affects water movement. The cost is that the model needs soil hydraulic properties for every layer, and those properties vary a lot over short distances. ThetaFlow sets out every equation it solves, so it also works for teaching.

![ThetaFlow banner](/images/portfolio/thetaflow-banner.svg)

## Side by side

| | SCIMAP | CRUM3 | ThetaFlow |
|---|---|---|---|
| **Question** | Where are the likely sources? | How much water, when, and by which pathway? | How does water move through the soil? |
| **Approach** | Risk-based index | Distributed, physically based catchment model | Numerical solution of the Richards equation |
| **Time step** | None: results are time-averaged | Minutes, for single storms to many years | Adaptive sub-steps |
| **Space** | 5 m grid, catchment to national | Grid joined to a river network, from 0.01 to over 1,000 km² | Soil column, or a 2D grid of columns |
| **Soil water** | Topographic wetness, via the Network Index | Root zone, deeper soil and groundwater stores | Many layers, with retention and conductivity curves |
| **Inputs** | DEM, land cover, rainfall | Adds soils, weather series and the river network | Adds soil hydraulic properties for each layer |
| **Outputs** | Relative risk maps | Hydrographs, water balance, connectivity maps, tracers and flow paths | Soil moisture profiles and fluxes, animations |

## Other points on the range

- **Lumped conceptual models.** [HBV-Light](/portfolio/camels-hbv-light/) treats a catchment as a few connected stores and runs at a daily time step. It is quick to calibrate and well suited to teaching and to comparing many catchments.
- **Statistical emulators.** [ManyFEWS](/portfolio/manyfews/) replaces a 2D flood inundation model with a statistical emulator, so that flood warnings can be produced fast enough to run whole ensembles of weather forecasts.
- **2D hydraulic models.** [LISFLOOD-FP](/portfolio/qgis-lisflood-fp/) simulates flood inundation across the floodplain, where the question is the depth and extent of flooding rather than where the water came from.

## Choosing the level of detail

- **Start from the decision.** To target where to act, such as where to put buffer strips or tree planting, a relative risk map may be all that is needed, and it can be made everywhere.
- **Add process detail when timing or volumes matter.** Questions about flood peaks, the water balance, or the response to land use and climate change need a dynamic model such as CRUM3.
- **Go to the physics when the soil is the question.** Infiltration, soil moisture and recharge through a layered soil need a model like ThetaFlow.
- **Use the models together.** The detailed models can test the assumptions in the simpler ones, as CRUM3 did for the Network Index, and the simpler ones can show where detailed modelling and monitoring are worth the effort.
