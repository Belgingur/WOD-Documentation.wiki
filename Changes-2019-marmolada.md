This page lists client-visible changes introduced in the [2019-marmolada release](https://github.com/orgs/Belgingur/projects/13). See also [Changes in other releases](https://github.com/Belgingur/WOD-Documentation/wiki/WOD-API-Change-Logs).

For documentation of the APIs in question, please go to the [WOD Swagger UI](https://wod.belgingur.is/api/v2/ui/) page.


## New Features

#### New API calls
- New `variables/upstream` API returning metadata about the variables available in upstream forecasts:
  - `GET /data/meta/variables/upstream/{upstream}`
  - `GET /data/meta/variables/upstream/{upstream}/all`

- The `station` and `observation` data APIs are moved to a new location and available as the following calls from the main API:
  - `GET /observation/data/{station}/vars/{vars}/dates/{start_date},{end_date}/data.json`
  - `GET /observation/station/domain/center/{lat},{lon}/sn/{extent_sn}/we/{extent_we}/proj/{proj}/data.json`

- New `observation` API to find measurement stations within a bounding box of longitudes and latitudes has been added:
  - `GET /observation/station/bounding_box/south/{ymin}/west/{xmin}/north/{ymax}/east/{xmax}/data.json`

- The APIs returning variables for job or schedule have been merged in a way that is compatible with both of the older APIs:
  - `GET /data/meta/variables/{forecast_type}/{forecast}/{domain_n}` replaces
    - `GET /data/meta/variables/job/{job}/{domain_n}`
    - `GET /data/meta/variables/schedule/{schedule}/{domain_n}`

  - `GET /data/meta/variables/{forecast_type}/{forecast}/{domain_n}/all` replaces
    - `GET /data/meta/variables/job/{job}/{domain_n}/all`
    - `GET /data/meta/variables/schedule/{schedule}/{domain_n}/all`


#### New WOD Variables

  - New `lightning_probability` and `lightning_rate` variables in forecast domains with a resolution of 4km or better. We will be tuning these variables over the next few weeks as we get more data to work with.
  - New `lwe_snow_depth` variable available from WOD frorecasts as well as upstream GFS forecasts. They give the liquid-water-equivalent of accumulated snow on the surface.

## Breaking Changes

#### Web Links

- The [WOD Swagger UI](https://wod.belgingur.is/api/v2/ui/) has been upgraded and deep links to end-points have changed. Please update any affected bookmarks or documentation links.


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

#### Deprecated Host Name

- The main hosted WOD API server is now called `wod.belgingur.is` rather than `wod-verne.belgingur.is`. The old name will work for some time but is not guaranteed to work indefinitely.

#### Deprecated API calls
- API calls for `stations` and `observations` in `Truthy` API have been moved and the old versions are now deprecated and will be removed in the next release:

    - `GET /observations/{station}/vars/{vars}/dates/{start_date},{end_date}/data.json` 
    - `GET /stations/domain/center/{lat},{lon}/sn/{extent_sn}/we/{extent_we}/proj/{proj}/data.json`