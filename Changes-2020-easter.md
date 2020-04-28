**This page lists client-visible changes introduced in the [2020-easter](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F23) release on 2020-04-28**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## Rapid Refresh Upstream Forecast

Support for [NOAA's Rapid Refresh (RAP) Forecast](https://rapidrefresh.noaa.gov/) has been added. It is a high-resolution forecast covering North America and Central America and stretching into northern Europe and northern South America. Its most appealing feature is that it is updated every hour with new observations incorporated.

It is supported by all the appropriate APIs and is available as the `rap` upstream forecast on Belgingur's production servers. 

Examples:
- https://wod.belgingur.is/api/v2/plot/point/upstream/rap/latlon/64.135,-21.877/meteogram.svg
- https://wod.belgingur.is/api/v2/plot/point/upstream/rap/latlon/64.135,-21.877/ensemble.svg
- https://wod.belgingur.is/api/v2/data/point/upstream/rap/latlon/64.135,-21.877/vars/@meteogram.json
- https://wod.belgingur.is/api/v2/data/meta/variables/upstream/rap

## New Ensemble plot

A new option has been added to the plot API, to plot available ensemble variables (air temperature, wind and precipitation for the weather plots, wave properties - same as on the spread wavegram - on the wave plots). 
The new option can be used in the following calls:

- `GET ​/plot​/point​/upstream​/{upstream}​/latlon​/{lat},{lon}​/ensemble.{img_fmt}`
- `GET /plot/point/{forecast_type}/{forecast}/{domain}/latlon/{lat},{lon}/ensemble.{img_fmt}`

and their `duration` versions. Note that for the WOD forecasts there will be no spread and mean data.

Examples: [New York](https://wod.belgingur.is/api/v2/plot/point/upstream/global-gefs/latlon/40.713,-74.006/ensemble.svg), [Reykjavík](https://wod.belgingur.is/api/v2/plot/point/upstream/global-gefs/latlon/64.135,-21.877/ensemble.svg), [Mexico City](https://wod.belgingur.is/api/v2/plot/point/upstream/global-gefs/latlon/19.433,-99.133/ensemble.svg), [Berlin](https://wod.belgingur.is/api/v2/plot/point/upstream/global-gefs/latlon/52.520,13.405/ensemble.svg), [Yangon](https://wod.belgingur.is/api/v2/plot/point/upstream/global-gefs/latlon/16.866,96.195/ensemble.svg)

#### Progress and Section Lines

This new plot shows a pink vertical line if the forecast is being updated just as the plot is made and grey lines where a forecast is composed of different sections such as different domains of a WOD forecast.

## New WOD Variables

#### Precipitation Period

A new variable `precipitation_period` is available in the observation APIs. It indicates how long a period the corresponding `lwe_precipitation_rate` variable applies to, in minutes. So if `lwe_precipitation_rate=3.333mm/hr` and `precipitation_period=180m` this means that 10mm of precipitation were collected over 3 hours for an average rate of 3.333mm/hr.

Currently all available precipitation observations have a collection period of 60 minutes but this will change as more data becomes available.

## Airports in the Station API

An option to return only stations located on airports has been added to the Station API. It is executed by adding `only=airport` query parameter at the end of these two endpoints:
- `GET ​/observation​/station​/bounding_box​/bottom_left​/{bl_lat},{bl_lon}​/top_right​/{tr_lat},{tr_lon}​/data.json`
- `GET /observation/station/domain/center/{lat},{lon}/sn/{extent_sn}/we/{extent_we}/proj/{proj}/data.json`

All airport stations now have two additional properties: `ref_icao` and `ref_iata` with the ICAO and IATA codes of the airport. This property will be returned where available for version of the Station API request.

## Deprecated Plot

The `ensemble` plot replaces the `spread_wavegram` plot which is deprecated and will be removed on 2020-06-01.

## Removed API fields

The `first_stale_time` array in the multipoint forecast API is now removed and `metadata[i].first_stale_time` must be used instead. It was [deprecated in `2020-dragonera`](https://github.com/Belgingur/WOD-Documentation/wiki/Changes-2020-dragonera#deprecated-api-fields).

