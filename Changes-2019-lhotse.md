This page lists client-visible changes introduced in the 2019-lhotse release as well as deprecations which will lead to removals in a subsequent release.

For documentation of the APIs in question, please go to the [WOD Swagger UI page](https://wod-verne.belgingur.is/api/v2/ui/)

## New Features

### New APIs

- `POST /data/point/new/{forecast_type}/{forecast}/{domain}/multipoint.csv` joins the existing `.json` version but returns the data in a pivoted and denormalised CSV format.

- `GET /data/point/upstream/{upstream}/latlon/{lat},{lon}/duration/{duration_unit}/{duration_length}/vars/{vars}.{fmt}` returns upstream GWES or (still limited) GFS upstream data but limit it to a certain duration.

- `GET /plot/point/upstream/{upstream}/latlon/{lat},{lon}/duration/{duration_unit}/{duration_length}/{plot}.{img_fmt}` returns meteograms, wavegrams or other point-forecast plots for upstream data but limits them to a certain duration

- `GET  /plot/point/{forecast_type}/{forecast}/{domain}/latlon/{lat},{lon}/duration/{duration_unit}/{duration_length}/meteogram.{img_fmt}` returns meteograms or other point-forecast plots for WOD forecast data but limits them to a certain duration.

### New WOD Variables

- `solar_irradiance_horizontal_tracked` which estimates power available to a solar panel which tracks the sun from East to West but is flat on the ground at solar noon.


## Breaking Changes

### API Response changes

- **TODO:** multipoint response change

### Renamed WOD Variables

- `solar_irradiance_laterally_tracked` → `solar_irradiance_tilted_tracked` to avoid confusion with the new `solar_irradiance_horizontal_tracked`


## Deprecations

### Deprecated API calls

- API calls only used by the removed Truthy Widget have been deprecated and will be removed in the next release:

    - `/{deployment_id}`
    - `/{deployment_id}/{schedule}/{domain}`
    - `/{deployment_id}/{schedule}/{domain}/{station}/{variable}-{forecast_age}`

- API calls for historical forecast data for weather stations has been removed. This is now done by requesting point-forecasts for old jobs and arbitrary points within the job's domain:

    - `/forecast/{schedule}/{domain}/{station}/{variable}/{forecast_age}/{analysis_hours}`
    - `/forecast/{schedule}/{domain}/{station}/{variable}/{forecast_age}/{analysis_hours}/{start_date},{end_date}`


## Removals

### Removed Features

The **Truthy Widget** has been removed in its entirety. It had out-lived its usefulness, was not being used, and required a lot of code to be maintained as we develop the rest of the WOD System.

### Removed API calls

- The aggregate point-forecast APIs have been removed as they were disused and would have required maintenance. The APIs are:

    - `/data/point/schedule/{schedule}/{domain}/latlon/{lat},{lon}/vars/{vars}/aggregate/{tz}.{fmt}`
    - `/data/point/schedule/{schedule}/{domain}/latlon/{lat},{lon}/vars/{vars}/aggregate/{tz}/date/yesterday.{fmt}`
    - `/data/point/schedule/{schedule}/{domain}/multipoint/aggregate/{tz}/date/yesterday.json`
