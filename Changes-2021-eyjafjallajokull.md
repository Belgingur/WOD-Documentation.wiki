**This page lists client-visible changes introduced in the [2021-eyjafjallajokull](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F38) release on 2021-03-22**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases


## NOAA GFSv16

The [Global Forecast System](https://www.ncdc.noaa.gov/data-access/model-data/model-datasets/global-forcast-system-gfs) from NOAA/NCAR has been updated to version 16 which has [many improvements](https://www.weather.gov/media/notification/pns20-44gfs_v16.pdf) for accuracy.


## WRF model update

We have updated the WRF model from v3.9.1 to v4.1.2 to enable the dust and volcanic improvements below. This should also improve model accuracy.


## Volcanic Emissions

Due to the eruption on Reykjanes we have overhauled the support for volcanic dispersion forecasts including propagation of SO2 and volcanic ash in atmosphere between runs. The volcanism plots have been significantly improved and all of this has been deployed on [gos.belgingur.is](https://gos.belgingur.is/).


## Dust Forecasts

The variable `total_dust_concentration_in_air` has been renamed to `mass_concentration_of_dust_in_air` for consistency with the volcanism variables `mass_concentration_of_volcanic_ash_in_air` and `mass_concentration_sulfur_dioxide_in_air` among others.

We have also made propagation of dust state work so dust clouds can develop over multiple model runs instead of appearing to start with clear skies every 6 hours.

Finally the old dust plots have been ported to the new plotting server now that there is useful dust data available.


## Observation Imports

Observations from Vegagerðin (Icelandic Road Authority), which are collected every 10 minutes, are now available in the system shortly after they are made (usually with less than 20 minute delay), instead of being updated once per hour.
