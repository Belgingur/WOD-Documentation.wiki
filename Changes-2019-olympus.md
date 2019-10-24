This page lists client-visible changes introduced in the [2019-olympus release](https://github.com/orgs/Belgingur/projects/15). See also [Changes in other releases](https://github.com/Belgingur/WOD-Documentation/wiki/WOD-API-Change-Logs).

For documentation of the APIs in question, please go to the [WOD Swagger UI](https://wod.belgingur.is/api/v2/ui/) page.


## New API calls
The `multipoint` POST APIs received an option to ask for "all" domains, which will result in data from outer domain being appended after the inner domain has been consumed. Analogous feature has already been provided in single-point GET APIs. Adding this option required a change in the response schema, to allow for multiple timelines and extended metadata about forecast fragments being joined together. For compatibility reasons with the previous multipoint version, `time` and `timestamps` fields are kept in those requests that ask for concrete domain number. These fields are now deprecated and will be removed after three months. The new response schema can be found [here](https://wod.belgingur.is/api/v2/ui/#/data-point/post_data_point__forecast_type___forecast___domain__multipoint__fmt_) (see "schema" tab under response description).

#### Amazing API:

`GET /foo/bar` now does amazing new things

#### Wondrous APIs:

These end-points have been added for doing new and wondrous things:
- `GET /hobbiton/bilbo`
- `GET /hobbiton/frodo`

## New WOD Variables

#### Necromancy

These new variables have been added for the scientific discipline of necromancy:
- `soul_flux` - Total flow of soul through the surface
- `soul_flux_good` - The portion of `soul_flux` which is considered good and can is expected to ultimately head upwards
- `soul_flux_evil` - The portion of `soul_flux` which is considered good and can is expected to ultimately head downwards


## Renamed WOD Variables



## Removed Features


## Removed API calls


## Deprecated API calls
`time` and `timestamps` fields in multipoint APIs are now deprecated. Use times[0] and appropriate fields in `sections[0]` and `first_stale_time[0]` to replace them. The removal of the deprecated fields is planned on 15 January 2020.