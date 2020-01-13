**This page lists client-visible changes introduced in the [2019-qingagssat](https://github.com/orgs/Belgingur/projects/17) release on 2020-01-13**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## Updated Observation Data APIs

#### New CSV Responses

- `GET /observation/data/{station}/vars/{vars}/dates/{start_date},{end_date}/data.csv` returns observation data in CSV format with minimal meta-data and only a single-line for column headers.
- `GET /observation/data/{station}/vars/{vars}/dates/{start_date},{end_date}/data.ext.csv` returns observation data in CSV format with full meta-data.

We will be migrating other CSV APIs to this setup in the future.

#### New Provider Information

`GET /observation/data/{station}/vars/{vars}/dates/{start_date},{end_date}/data.{ext}` now returns data provider meta-data in a top-level structure (except in the minimal CSV version).

## Updated Station Listing APIs

There are two [station listing APIs](https://wod.belgingur.is/api/v2/ui/#/observations):
- `GET /observation/station/bounding_box/bottom_left/{bl_lat},{bl_lon}/top_right/{tr_lat},{tr_lon}/data.json`
- `GET /observation/station/domain/center/{lat},{lon}/sn/{extent_sn}/we/{extent_we}/proj/{proj}/data.json`

They have been updated in the same ways:
- The response now contains a `providers` list at the top level with information about the organisations providing the station data.
- The `stations[n].provider_name` fields are gone and instead `stations[n].provider_ref` can be used to look up the provider's meta-data by `providers[n].ref` 
- The providers may have an `aggregator` field which is the `ref` value of the provider which aggregated and distributed this data.
- The call now takes an `include` list of flags and specifying `observation` will return the latest observation for each station in the list.

**Example:** https://wod.belgingur.is/api/v2/observation/station/bounding_box/bottom_left/63.38,-24.7/top_right/66.58,-13.3/data.json?include=observation

## Station Clean-up and Meta-data

Weather stations with no data and other uninteresting ones have been removed. The remaining stations have much more meta-data avilable for the providers, such as acronyms, area of operations and URLs.

The APIs also now have proper swagger specifications.