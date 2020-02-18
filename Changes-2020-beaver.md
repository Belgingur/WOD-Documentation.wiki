**This page lists client-visible changes introduced in the [2020-beaver](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F19) release on 2020-02-17**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## New API calls

#### Multi-Station Observation API:

`POST /observation/data.{fmt}` returns observations for multiple station references and variables defined in the request payload. It can replace multiple calls to the `/observation/data/{station}/vars/{vars}/dates/{start_date},{end_date}/data.{fmt}` `GET` API. Available response formats are: json, csv, ext.csv (comma-separated with headers). Request payload example and the response schema are available on the API UI page.

#### Multi-Point Forecast API for Upstream Forecasts:

`POST /data/point/upstream/{upstream}/multipoint.{fmt}` is a new API equivalent to the existing multi-point forecast API but returns data from upstream forecasts such as `global-gfs` or `global-gfs-1`

## New Upstream Forecast Data

#### New Upstream Forecast

There is a new `global-gfs-1` upstream forecast available which is a 5 day global GFS forecast with hourly data. This is different from the existing `global-gfs` forecast which is a 16 day forecast with 3-hourly data.

#### New Variable

The GFs upstream forecasts such as `global-gfs` and `global-gfs-1` now include the `air_pressure_at_sea_level` variable so the full `@meteogram` variable list is available.
