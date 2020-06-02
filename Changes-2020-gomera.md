**This page lists client-visible changes introduced in the [2020-gomera](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F25) release on 2020-06-02**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## DWD COSMO-D2 Upstream Forecast

We have added support for [Deutscher Wetterdienst](https://www.dwd.de/)'s [COSMO-DE](https://www.dwd.de/EN/research/weatherforecasting/num_modelling/01_num_weather_prediction_modells/regional_model_cosmo_de.html?nn=480860) Domain 2 upstream model. It:
- Covers Germany, Switzerland, Austria and parts of neighbouring countries
- Is updated every 3 hours
- Goes out to 27 hours except the one from the 3Z analysis which goes to 45 hours

We have configured this as two upstream forecasts:
- The 3-hourly [`cosmo`](https://wod.belgingur.is/api/v2/plot/point/upstream/cosmo/latlon/52.5,13.3/meteogram.svg?include=now,model,analysis) forecast which goes out to 27 hours
- The daily [`cosmo-3z`](https://wod.belgingur.is/api/v2/plot/point/upstream/cosmo-3z/latlon/52.5,13.3/meteogram.svg?include=now,model,analysis) forecast from the 3Z analysis which goes out to 45 hours

This is the first upstream model where we make 3D variables available in the APIs, and the full list of available variables is in the [meta-data API](https://wod.belgingur.is/api/v2/data/meta/variables/upstream/cosmo).

**Examples:**
- https://wod.belgingur.is/api/v2/data/point/upstream/cosmo/latlon/52.5,13.3/vars/wind_speed_at_123m_agl,air_density_at_123m_agl.json
-  https://wod.belgingur.is/api/v2/data/point/upstream/cosmo/latlon/52.5,13.3/vars/air_temperature_at_960hPa,air_pressure_at_300m_asl,height_at_0z.json


## WOD API Updates

### Setting expire date in schedule creating API
It is now possible to add `expires` in the request body of this API `POST
​/meta​/job​/{job}​/schedule`. This can be used to create short-lasting schedules, e.g. oriented at specific events.

## Renamed WOD Variables
The `water_mixing_ratio` variable has been renamed to the more accurate `water_vapor_mixing_ratio` and the same for the `_at_2m_agl` version.

## Trellis map adjustments
Small adjustments have been made to the Trellis basemap, including better visibility of ice caps and coastlines and cleaner representation of states.