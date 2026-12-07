---
title: "Virtual river gauges from satellite altimetry"
excerpt: "Bilingual English and French teaching notebooks, with a Python package, for building virtual river gauges from ICESat-2 and SWOT satellite data, with examples from DR Congo, Fiji and Botswana."
collection: portfolio
---

![World map of the 248,673 SWOT river reaches, with the ready-made stations](https://simreaney.github.io/virtualgauge/images/banner_light.png)

**[Source on GitHub](https://github.com/simreaney/virtualgauge)** · [Open the student notebook in Google Colab](https://colab.research.google.com/github/simreaney/virtualgauge/blob/main/Virtual_River_Gauges_Student.ipynb)

`virtualgauge` is teaching material for hydrologists in national services, in English and French. It shows how to build virtual river gauges from ICESat-2 and SWOT satellite altimetry. The worked examples are the Congo at Kinshasa–Brazzaville (DR Congo) and the Rewa River (Fiji). There are also six more stations in the Congo basin, nine in Botswana, ready-made examples on every continent, and the option to choose any river in the world.


## Four notebooks

| Notebook | For |
|---|---|
| Virtual river gauges | Students: results first, one line of code per step, with questions to discuss and interactive maps (English or French) |
| SWOT flood depth | Students: map a flood with SWOT by comparing passes before and after it, giving the newly flooded area, the rise of the water and the flood depth. The examples are the Congo at Kinshasa (2023–24) and the Okavango Delta (2025). English only |
| Congo navigability | Students: download SWOT levels for all 4,444 reaches of the Congo basin and map how navigable the rivers are today, relative to their lowest and highest recorded levels. The result can be saved as a GeoPackage for QGIS (English or French) |
| Full method | Trainers and advanced users: the complete workflow with all the code |

The data come from ICESat-2 (via SlideRule Earth), SWOT (via Hydrocron), the SWORD river database and the GEOGloWS retrospective streamflow model. None of these needs a login for the gauge workflow. The flood maps need a free NASA Earthdata account. Where GEOGloWS is far from flows measured nearby, the package warns that the rating curve should not be trusted.

The code and notebooks are released under the GNU GPL v3.
