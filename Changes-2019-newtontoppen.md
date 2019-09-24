This page lists client-visible changes introduced in the [2019-newtontoppen release](https://github.com/orgs/Belgingur/projects/14). See also [Changes in other releases](https://github.com/Belgingur/WOD-Documentation/wiki/WOD-API-Change-Logs).

For documentation of the APIs in question, please go to the [WOD Swagger UI](https://wod.belgingur.is/api/v2/ui/) page.


## New Features

#### New API calls

- `POST multipoint` now has a new version which allows requests to `all` domains as well as concrete domain and returns data in extended format, similar to the one in single-point `GET` requests. This new data format will replace the current `multipoint` response format in future releases:
    - `POST /data/point/{forecast_type}/{forecast}/{domain}/multipoint/new.{fmt}`
    - `POST /data/point/{forecast_type}/{forecast}/{domain}/duration/{duration}/{duration_unit}/multipoint/new.{fmt}`



#### New WOD Variables


## Breaking Changes

#### Renamed WOD Variables


## Removals

#### Removed Features


#### Removed API calls



## Deprecations

#### Deprecated API calls
