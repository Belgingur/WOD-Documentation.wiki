This page lists client-visible changes introduced in the [2019-marmolada release](https://github.com/orgs/Belgingur). See also [Changes in other releases](https://github.com/Belgingur/WOD-Documentation/wiki/WOD-API-Change-Logs).

For documentation of the APIs in question, please go to the [WOD Swagger UI](https://wod-verne.belgingur.is/api/v2/ui/) page.


## New Features

#### New API calls

- `GET /foo/bar` does amazing new things

- These end-points have been added for doing new and wondrous things:

    - `GET /hobbiton/bilbo`
    - `GET /hobbiton/frodo`

#### New WOD Variables


## Breaking Changes

#### Renamed WOD Variables


## Removals

#### Removed Features


#### Removed API calls
- API calls only used by Truthy Widget (removed in the previous release) have been removed:

    - `/{deployment_id}`
    - `/{deployment_id}/{schedule}/{domain}`
    - `/{deployment_id}/{schedule}/{domain}/{station}/{variable}-{forecast_age}`

- API calls for historical forecast data for weather stations have been removed. This is now done by requesting point-forecasts for old jobs and arbitrary points within the job's domain:

    - `/forecast/{schedule}/{domain}/{station}/{variable}/{forecast_age}/{analysis_hours}`
    - `/forecast/{schedule}/{domain}/{station}/{variable}/{forecast_age}/{analysis_hours}/{start_date},{end_date}`


## Deprecations

#### Deprecated API calls
