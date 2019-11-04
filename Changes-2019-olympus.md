This page lists client-visible changes introduced in the [2019-olympus release](https://github.com/orgs/Belgingur/projects/15). See also [Changes in other releases](https://github.com/Belgingur/WOD-Documentation/wiki/WOD-API-Change-Logs).

For documentation of the APIs in question, please go to the [WOD Swagger UI](https://wod.belgingur.is/api/v2/ui/) page.

## New API Calls
### New Multipoint Forecast API
The `multipoint` POST APIs received an option to ask for "all" domains, which will result in data from outer domain being appended after the inner domain has been consumed. Analogous feature has already been provided in single-point GET APIs. Adding this option required a change in the response schema, to allow for multiple timelines and extended metadata about forecast fragments being joined together. For compatibility reasons with the previous multipoint version, `time` and `timestamps` fields are kept in those requests that ask for concrete domain number. These two fields are now deprecated and will be removed in January 2020. The new response schema can be found [here](https://wod.belgingur.is/api/v2/ui/#/data-point/post_data_point__forecast_type___forecast___domain__multipoint__fmt_) (see "schema" tab under response description).

### New Specification Page
The definitions of the API have been moved from Swagger 2.0 to OpenAPI 3.0. The new specification description can be found on [https://wod.belgingur.is/api/v2/openapi.json](https://wod-ci.belgingur.is/api/v2/openapi.json).


## Deprecated API Calls
### Deprecated Multipoint Forecast Response Fields
`time` and `timestamps` fields in `multipoint` POST APIs are now deprecated. Use `times[0]` and appropriate fields in `sections[0]` and `first_stale_time[0]` to replace them. The removal of the deprecated fields is planned for 15 January 2020.