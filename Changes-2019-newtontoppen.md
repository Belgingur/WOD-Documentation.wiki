This page lists client-visible changes introduced in the [2019-newtontoppen release](https://github.com/orgs/Belgingur/projects/14). See also [Changes in other releases](https://github.com/Belgingur/WOD-Documentation/wiki/WOD-API-Change-Logs).

For documentation of the APIs in question, please go to the [WOD Swagger UI](https://wod.belgingur.is/api/v2/ui/) page.


## New API Calls

#### ~New Multi-Point Forecast API~

  This API change has been reverted. An upcoming release will contain a change to the existing multipoint API which gives the same new features in a simpler structure which will be easier to migrate to.

  - ~`POST /data/point/{forecast_type}/{forecast}/{domain}/multipoint/new.{fmt}`~
  - ~`POST /data/point/{forecast_type}/{forecast}/{domain}/duration/{duration}/{duration_unit}/multipoint/new.{fmt}`~

  Improvements over the old API:
  - Allows requests to **`all` domains** as well as a **specific domain**
  - Returns a data in extended format with lots of **meta-data**, similar to the one in single-point `GET` requests.
  - Can return data in `CSV` format

  ~This new data format will replace the current `multipoint` response format in future releases as described in the [Deprecations](#old-multi-point-forecast-api) below.~


## Breaking API Changes

#### Point Forecast Meta-Data

In point forecast responses, `output_range` in the forecast metadata now contains exclusive upper boundary instead of inclusive. That is, for indices `0, 1, 2, 3`, the `output_range` will now have value `[0, 4]` instead of `[0, 3]`.


## Removed API Calls

#### Old Observations APIs

The old locations for the observations and stations APIs at `api/v2/truthy/*` are removed and only the new ones at `api/v2/observation/*` remain.


## Deprecated API calls

#### ~Old Multi-Point Forecast API~

The new API has been reverted and a simple migration plan will appear in an upcoming release.