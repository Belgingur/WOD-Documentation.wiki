**This page lists client-visible changes introduced in the [2020-beaver](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F19) release on 2020-02-17**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## New API calls

#### Multi-Station Observation API:

`POST /observation/data.{fmt}` returns observations for multiple station references and variables defined in the request payload. It can replace multiple calls to the `/observation/data/{station}/vars/{vars}/dates/{start_date},{end_date}/data.{fmt}` `GET` API. Available response formats are: json, csv, ext.csv (comma-separated with headers). Request payload example and the response schema are available on the API UI page.


## Renamed WOD Variables



## Removed Features


## Removed API calls


## Deprecated API calls
