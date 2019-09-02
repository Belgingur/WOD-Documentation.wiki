This page lists client-visible changes introduced in the [2019-lhotse release](https://github.com/orgs/Belgingur/projects/12) as well as deprecations which will lead to removals in a subsequent release. See also [Changes in other releases](https://github.com/Belgingur/WOD-Documentation/wiki/WOD-API-Change-Logs).

For documentation of the APIs in question, please go to the [WOD Swagger UI](https://wod-verne.belgingur.is/api/v2/ui/) page.

## New Features

#### New API calls

- `POST /data/point/new/{forecast_type}/{forecast}/{domain}/multipoint.csv` joins the existing `.json` version but returns the data in a pivoted and denormalised CSV format.

- There are new APIs for returning point-forecast data or point-forecast plots from upstream or WOD forecast data which are limited to a certain duration. The APIs are:

    - `GET /data/point/{forecast_type}/{forecast}/{domain}/latlon/{lat},{lon}/duration/{duration}/{duration_unit}/vars/{vars}.{fmt}`
    - `GET /data/point/{forecast_type}/{forecast}/{domain}/latlon/{lat},{lon}/duration/{duration}/{duration_unit}/meteogram.xml`
    - `POST /data/point/{forecast_type}/{forecast}/{domain}/duration/{duration}/{duration_unit}/multipoint.{fmt}`
    - `GET /data/point/upstream/{upstream}/latlon/{lat},{lon}/duration/{duration}/{duration_unit}/vars/{vars}.{fmt} `
    - `GET /plot/point/{forecast_type}/{forecast}/{domain}/latlon/{lat},{lon}/duration/{duration}/{duration_unit}/meteogram.{img_fmt}`
    - `GET /plot/point/upstream/{upstream}/latlon/{lat},{lon}/duration/{duration}/{duration_unit}/{plot}.{img_fmt}`

- The APIs returning data or plots for all domains of a job or schedule or for a specific one have been merged in a way that is compatible with both of the older APIs:

    - `GET /data/point/{forecast_type}/{forecast}/{domain}/latlon/{lat},{lon}/vars/{vars}.{fmt} ` replaces
        - `GET /data/point/{forecast_type}/{forecast}/{domain}/latlon/{lat},{lon}/vars/{vars}.{fmt}`
        - `GET /data/point/{forecast_type}/{forecast}/all/latlon/{lat},{lon}/vars/{vars}.{fmt}`

    - `GET /data/point/{forecast_type}/{forecast}/{domain}/latlon/{lat},{lon}/meteogram.xml` replaces
        - `GET /data/point/{forecast_type}/{forecast}/{domain}/latlon/{lat},{lon}/meteogram.xml`
        - `GET /data/point/{forecast_type}/{forecast}/all/latlon/{lat},{lon}/meteogram.xml`

    - `GET /plot/point/{forecast_type}/{forecast}/{domain}/latlon/{lat},{lon}/meteogram.{img_fmt}` replaces
        - `GET /plot/point/{forecast_type}/{forecast}/{domain}/latlon/{lat},{lon}/meteogram.{img_fmt}`
        - `GET /plot/point/{forecast_type}/{forecast}/all/latlon/{lat},{lon}/meteogram.{img_fmt}`

#### New WOD Variables

- `solar_irradiance_horizontal_tracked` which estimates power available to a solar panel which tracks the sun from East to West but is flat on the ground at solar noon.


## Breaking Changes

#### Renamed WOD Variables

- `solar_irradiance_laterally_tracked` → `solar_irradiance_tilted_tracked` to avoid confusion with the new `solar_irradiance_horizontal_tracked`


## Removals

#### Removed Features

The **Truthy Widget** has been removed in its entirety. It had out-lived its usefulness, was not being used, and required a lot of code to be maintained as we develop the rest of the WOD System.

#### Removed API calls

- The aggregate point-forecast APIs have been removed as they were disused and would have required maintenance. The APIs are:

    - `/data/point/schedule/{schedule}/{domain}/latlon/{lat},{lon}/vars/{vars}/aggregate/{tz}.{fmt}`
    - `/data/point/schedule/{schedule}/{domain}/latlon/{lat},{lon}/vars/{vars}/aggregate/{tz}/date/yesterday.{fmt}`
    - `/data/point/schedule/{schedule}/{domain}/multipoint/aggregate/{tz}/date/yesterday.json`


## Deprecations

#### Deprecated API calls

- API calls only used by the removed Truthy Widget have been deprecated and will be removed in the next release:

    - `/{deployment_id}`
    - `/{deployment_id}/{schedule}/{domain}`
    - `/{deployment_id}/{schedule}/{domain}/{station}/{variable}-{forecast_age}`

- API calls for historical forecast data for weather stations has been removed. This is now done by requesting point-forecasts for old jobs and arbitrary points within the job's domain:

    - `/forecast/{schedule}/{domain}/{station}/{variable}/{forecast_age}/{analysis_hours}`
    - `/forecast/{schedule}/{domain}/{station}/{variable}/{forecast_age}/{analysis_hours}/{start_date},{end_date}`
