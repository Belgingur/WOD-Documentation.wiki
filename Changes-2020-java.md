**This page lists client-visible changes introduced in the [2020-java](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F28) release on 2020-08-31**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases


## New Observation APIs

### Nearest Station API

It is now possible to find stations closest to a point with [this](https://wod.belgingur.is/api/v2/ui/#/observations/get_observation_station_nearest_latlon__lat___lon__data_json) API
 `GET /observation​/station​/nearest​/latlon​/{lat},{lon}​/data.json`. Optional `limit` (defaults to 5) and `radius` (defaults to 50km) query parameters can be used to limit the search. Apart from that, query parameters from other Station APIs can be used. Each returned station has distance and azimuth from the requested point.

### Observation Import API

A new API has been added to import observation data into WOD system: `POST ​/observation​/import`. The data is imported as json, and the schema for the format can be found in the [UI](https://wod.belgingur.is/api/v2/ui/#/observations/post_observation_import). Prior to the import, the metadata about the data provider must be provided to Belgingur and a token allowing provider to import the data is received.


## New Soil Moisture Support

### Soil Moisture Plot

There is a new plot type available which shows the (relative) soil moisture at surface-level. It can bee seen on the [Trellis Demo](https://wod.belgingur.is/widgets/trellis-1/demo/) page, at least in these forecasts:
- "South America / S-America"
- "South America / Brazil-a"
- "South America / SE-Brazil"


### Variables

The following variables have been added to support the above plots and 3rd party integrations. They are available in all WOD forecasts but no upstream forecasts at this point:
- `soil_relative_moisture_at_surface` [fraction]
- `soil_moisture_at_surface` [m³/m³]
- `soil_moisture_saturation_point` [m³/m³]


## 50 vertical levels in Rapid Refresh Forecast

The Rapid Refresh Forecast, available as `upstream/rap` in the APIs, now supports the full 50 vertical levels to support aviation and rocketry.


## Other API Changes:

### `null` for non-finite numbers

The APIs now consistently return `none` in JSON responses for `NaN` as well as plus-minus infinity or masked out values.

### More compact JSON responses

The JSON text returned by APIs is now more compact without white-space or new-lines. It will decode to the same data on the client-side regardless.
