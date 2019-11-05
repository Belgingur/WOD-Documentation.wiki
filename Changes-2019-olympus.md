This page lists client-visible changes introduced in the [2019-olympus release](https://github.com/orgs/Belgingur/projects/15). See also [Changes in other releases](https://github.com/Belgingur/WOD-Documentation/wiki/WOD-API-Change-Logs).

For documentation of the APIs in question, please go to the [WOD Swagger UI](https://wod.belgingur.is/api/v2/ui/) page.

### API Specification Update
The definitions of the API have been moved from Swagger 2.0 to OpenAPI 3.0. The new specification description can be found on [https://wod.belgingur.is/api/v2/openapi.json](https://wod-ci.belgingur.is/api/v2/openapi.json) and replaces the previous `swagger.json` file.


### New upstream forecast
The `global-cfs` forecast has been improved to where it can be used, although it still has very limited variables available. It can be accessed with e.g.:
- https://wod.belgingur.is/api/v2/data/point/upstream/global-cfs/latlon/64.135,-21.877/duration/60/days/vars/air_temperature_at_2m_agl,wind_speed_at_10m_agl.json
- https://wod.belgingur.is/api/v2/data/meta/variables/upstream/global-cfs
- https://wod.belgingur.is/api/v2/plot/point/upstream/global-cfs/latlon/64.135,-21.877/duration/60/days/meteogram.svg

### New Multipoint Forecast API
The `multipoint` `POST` APIs received an option to ask for "all" domains, which will result in data from outer domains being appended after an inner domain has been consumed. An analogous feature has already been provided in [single-point `GET` APIs](https://wod-ci.belgingur.is/api/v2/ui/#/data-point/get_data_point__forecast_type___forecast___domain__latlon__lat___lon__vars__vars___fmt_). Adding this option required a change in the response schema to allow for multiple timelines and extended metadata about the forecast fragments being joined together. Each `point` in the response now has a `metadata_index` field and when multiple timelines are returned, the information in `times[point.metadata_index]` and `sections[point.metadata_index]` applies to that `point`. In existing code which requests a concrete and not `all` domains, then `times[0]` and `sections[0]` can be used instead.

The new response schema can be found in the [WOD Swagger UI](https://wod.belgingur.is/api/v2/ui/#/data-point/post_data_point__forecast_type___forecast___domain__multipoint__fmt_) in the "schema" tab under "response description".


### Deprecated Multipoint Forecast Response Fields

For compatibility with the previous multipoint version, the `time` and `timestamps` fields in the `multipoint` POST API are kept in those requests that ask for a concrete domain number. These two fields are now deprecated and you can use `times[0]` and appropriate fields in `sections[0]` and `first_stale_time[0]` to replace them in all existing code. The removal of the deprecated fields is planned for **15th January 2020**.
