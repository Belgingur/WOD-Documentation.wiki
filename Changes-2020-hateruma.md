**This page lists client-visible changes introduced in the [2020-hateruma](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F26) release on 2020-06-16**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## New WOD Variables

### Vertical Interpolation

Vertical interpolation is now available in the optimised data files from native WOD forecasts as well as the DWD COSMO-D2 (`dwd-cosmo-d2`), and NCAR Rapid Refresh (`rap`) upstream forecasts. This menas that while we generally have access to variables and their traditional heights such as `wind_speed_at_10m_agl` and some times at specific pre-selected heights like `wind_speed_at_80m_agl` we now have access to variables at arbitrary other heights as long as they are above the lowest model level and below the highest level that's stored for this particular forecast, which varies, but is expected to go to at least 300m for wind-power users.

**Examples:**
- `wind_speed_at_123m_agl`
- `air_temperature_at_250m_asl`
- `air_temperature_at_950hPa`

### Wind-power

There is a new `wind_power_density` variable available wherever we have `wind_speed` and `air_density` information which includes all WOD native forecasts as well as the DWD COSMO-DE (`dwd-cosmo-d2`), and NCAR Rapid Refresh (`rap`) upstream forecasts.

**Examples:**
- TODO `dwd-cosmo-d2` Wind-power variables 
- TODO `WOD island-8-2` radio tower variables
- TODO `rap` radio tower variables

### NOAA/NCAR Climate Forecast System (CFS) Variables

We have added the following variables to the CFS forecast, available on the hosted WOD servers as `global-cfs`:
- `relative_humidity_at_2m_agl`
- `lwe_snowfall_rate`
- `snow_ratio`
- `cloud_area_fraction`
- `cloud_area_fraction_low`
- `cloud_area_fraction_middle`
- `cloud_area_fraction_high`

**Example:** TODO

Note that CFS does not have enough vertical resolution to make vertical interpolation useful.