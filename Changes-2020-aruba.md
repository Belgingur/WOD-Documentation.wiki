**This page lists client-visible changes introduced in the [2020-aruba](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F18) release on 2020-02-03**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## Updated Upstream Forecasts in APIs

#### Partial Forecasts

Point forecast APIs which return upstream forecast data (that is republish the GFS, CFS or similar forecasts) will now return data from partially downloaded forecasts with fallback data from the latest complete upstream forecast. This is exactly the same behaviour as for WOD forecast APIs.

#### More Extensive Meta-Data

The upstream forecast APIs now return the same meta-data structures as the WOD forecast APIs. This includes information about the model and analysis used for each part of the result data.

#### Better Error Handling

The APIs now:
- give better error messages
- gracefully handle when non-existent variables are requested
- select the correct height for 3D variables if no height is specified (`air_temperature` → `air_temperature_at_2m_agl`)

## Updated Upstream Meteogram Plots

The meteogram plots APIs which take data from upstream forecasts have been updated in a similar way. They show as much data as possible from the latest upstream forecast, then draw a pink dashed line, and continue with data from an earlier forecast.

## Removals 

The response fields [deprecated in the multi-point forecast API in November](https://github.com/Belgingur/WOD-Documentation/wiki/Changes-2019-olympus#deprecated-multipoint-forecast-response-fields) have now been removed as previously notified.
