**This page lists client-visible changes introduced in the [2020-easter](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F23) release on ????-??-??**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## Ensemble plot API 

A new option has been added to the plot API, allowing to plot available ensemble variables (air temperature, wind and precipitation for the weather plots, wave properties - same as on the spread wavegram - on the wave plots). 
The new option can be used in the following calls:

- `GET ​/plot​/point​/upstream​/{upstream}​/latlon​/{lat},{lon}​/ensemble.{img_fmt}`
- `GET /plot/point/{forecast_type}/{forecast}/{domain}/latlon/{lat},{lon}/ensemble.{img_fmt}`

and their `duration` versions. Note that for the WOD forecasts there will be no spread and mean data.
## Removed API fields

`first_stale_time` array in the multipoint forecast API is now removed. `metadata[i].first_stale_time` must be used instead.

