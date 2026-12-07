---
title: "ManyFEWS: the Many Flood Early Warning System"
excerpt: "A flood early warning system for communities that do not have one, combining ensemble weather forecasts, a catchment model and a statistical emulator of a 2D flood model."
collection: portfolio
---

**[Live forecast for Majalaya](https://simreaney.github.io/ManyFEWS/)** · [My fork on GitHub](https://github.com/simreaney/ManyFEWS) · [Main repository](https://github.com/DurhamARC/ManyFEWS)

ManyFEWS (the Many Flood Early Warning System) is designed to be deployed by a community where there is no flood warning system in place. Ensemble weather forecasts and historical reanalysis from the [Open-Meteo](https://open-meteo.com) API drive a catchment hydrological model, which in turn drives a flood inundation model. The key innovation is a statistical emulator of the 2D hydraulic flood model, which means warnings can be generated quickly and within an uncertainty framework.

ManyFEWS was developed in the [Java Flood One](/portfolio/portfolio-JavaFloodOne/) project, funded by UKRI NERC and Indonesia's Ristekdikti (grant [NE/S00310X/1](https://gtr.ukri.org/projects?ref=NE%2FS00310X%2F1)). The project lead is Prof. Simon Mathias (Durham Engineering), and I am a co-investigator. The software was built by Durham's Advanced Research Computing research software engineers, with the first implementation by Alison Clarke. Partners are the UK Centre for Ecology & Hydrology, the Bandung Institute of Technology and the Indonesian NGO Jaga Balai.

## My work on the system

In my fork I have:

- moved the weather inputs to Open-Meteo;
- separated the forecasting science from the Django web application into a standalone package, `manyfews-core`, which needs only `numpy` and `requests`. It includes two Google Colab notebooks: a walkthrough of each stage from weather to flood map, and an operational forecast;
- built a static forecast website for Majalaya, West Java, in English and Indonesian, with a button to show the user's GPS location on the map;
- added a Docker Compose quick start and fixed the continuous integration tests.
