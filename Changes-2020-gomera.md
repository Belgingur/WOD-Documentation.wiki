**This page lists client-visible changes introduced in the [2020-gomera](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F25) release on 2020-06-02**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## New WOD Variables

### Setting expire date in schedule creating API
It is now possible to add `expires` in the request body of this API `POST
​/meta​/job​/{job}​/schedule`. This can be used to create short-lasting schedules, e.g. oriented at specific events.

## Renamed WOD Variables

The `water_mixing_ratio` variable has been renamed to the more accurate `water_vapor_mixing_ratio` and the same for the `_at_2m_agl` version.

## Trellis map adjustments
Small adjustments have been made to the Trellis basemap, including better visibility of ice caps and coastlines and cleaner representation of states.