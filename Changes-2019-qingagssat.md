**This page lists client-visible changes introduced in the [2019-qingagssat](https://github.com/orgs/Belgingur/projects/17) release on ????-??-??**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## New API calls
#### CSV format for observations
We now allow for two versions of CSV file for observation API response:

`GET /observation​/data​/{station}​/vars​/{vars}​/dates​/{start_date},{end_date}​/data.csv` returns data with column names as the header,

`GET ​/observation​/data​/{station}​/vars​/{vars}​/dates​/{start_date},{end_date}​/data.ext.csv` returns data with metadata and column names prepended with `#` as the header.


## New WOD Variables

## Renamed WOD Variables

## Breaking changes
#### Modified API response format
`GET /observation​/station​/domain​/center​/{lat},{lon}​/sn​/{extent_sn}​/we​/{extent_we}​/proj​/{proj}​/data.json`:
response format has been modified in a way that `projection` is now under `domain` object instead of the document root.

## Removed Features

## Removed API calls

## Deprecated API calls
