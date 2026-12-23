# Climate and disaster occurrence thresholds

**Nonlinear Dynamics of Extreme Weather and Greenhouse Gas Feedbacks in an Energy Balance Climate Model**

This repository gives the data sources, estimation procedure, parameters and checks for the figures. It contains algorithms in mathematical form. The three equations describe a global temperature anomaly, an annual greenhouse gas emission proxy and a rate of reported weather-related disasters. The historical temperature and emission fit uses those two series alone.

## Contents

- [Figure algorithms](FIGURE_ALGORITHMS.md) cover Figures 1–15 and the comparisons in the tables.
- [Parameters](parameters.csv) gives the unrounded coefficients. The row marked grid uses the restricted occurrence fit. The unrestricted and restricted optima coincide through 2019. Staged means the direct climate fit followed by a separate occurrence fit. Conditional and coupled RMSE refer to observed and calculated temperature, respectively.
- [Critical rates](thresholds.csv) records the two terminal checks and the backward continuation at time zero. Horizons and crossing times are in years from 2024. Steps are per year. A negative continuation means the separating trajectory is outside the non-negative domain. The crossing columns use 0 for a level already exceeded, and the escape columns use −1 for a level not reached during integration. The final two check columns are terminal rates from initial perturbations when available.
- [Growth experiments](endpoints.csv) gives Cases I–V, with restricted equal to 1 for R and 0 for U. Suffixes 50 and 00 refer to 2050 and 2100. The two root columns use −1 when there are no real equilibrium rates. Percentiles describe parameter variation.
- [Spatial comparison](mapstats.csv) uses indices 0–3 for SSP1-2.6, SSP2-4.5, SSP3-7.0 and SSP5-8.5. Means are in days per year. Area fractions are percentages of the common observed area. Cell counts refer to the linear extrapolation before truncation.

## Data sources and selection

| Quantity | Source and selection |
| --- | --- |
| Annual temperature | [HadCRUT5 via Our World in Data](https://ourworldindata.org/grapher/temperature-anomaly), World, 1979–2024, annual anomalies relative to 1861–1890. See [Morice et al.](https://doi.org/10.1029/2019JD032361). Subtract 0.2864508 K for the model origin. This constant aligns the mean of the 1979–2019 anomalies with the earlier compilation. |
| Annual greenhouse gas emissions | [OWID greenhouse gas emissions](https://archive.ourworldindata.org/20260130-151748/greenhouse-gas-emissions.html), World, archived study series, 1979–2024. Divide tonnes of CO₂ equivalent per year by one billion. |
| Aggregate disasters | [OWID historical series](https://archive.ourworldindata.org/20260304-094028/grapher/number-of-natural-disaster-events.html), World, 1979–2024, all categories for Figure 1 only. |
| Weather-related reports | [EM-DAT via OWID](https://ourworldindata.org/grapher/natural-disasters-by-type), World, indicator 1352798 in the study extract, 2000–2024. Sum floods, storms (extreme weather), extreme temperatures, droughts and wildfires once per year. Exclude total rows. The sum is 8,514. Consult [EM-DAT](https://www.emdat.be/) for terms. |
| Warming pathways | [IPCC AR6 WGI Table SPM.1](https://www.ipcc.ch/report/ar6/wg1/chapter/summary-for-policymakers/) and [net CO₂ emissions for Figure SPM.4](https://doi.org/10.5285/bd65331b1d344ccca44852e495d3a049). |
| Hot days | [HadEX3 ET-SCI annual fields](https://www.metoffice.gov.uk/hadobs/hadex3/index_etsci.html), TXge30, using TXge35 only to define the shared complete-cell mask, 1979–2018. |

### Coverage and replication limits

Obtain third-party inputs from their providers under their respective terms. The original releases of the archived emission and all-category disaster series are unknown. The links identify the source families. A current download may differ from the archived observations. Exact reconstruction of those historical series requires the authors' archived extract. Checks on the extract are 33.813142 and 54.4334 Gt CO₂ equivalent per year at the two ends, and 14,169 aggregate reports. The temperature and emission states used for the numerical experiments are given in the algorithms.

The autonomous growth experiments and externally specified SSP temperatures answer different questions. The estimated occurrence equation performed worse than persistence during 2020–2024. The escape calculations diagnose a limitation of regulation at high rates. The maps measure hot days over observed cells. They do not allocate reported disasters geographically.
