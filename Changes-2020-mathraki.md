**This page lists client-visible changes introduced in the [2020-mathraki](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F31) release on 2020-11-11**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases


## Metadata Variables in Observation API
Metadata variables, such as `precipitation_period` and `wind_speed_max_period` are now available in the Observation API. Also, `lwe_precipitation_rate` is now returned with one decimal digit precision.

## Trellis Maps and Plots

These changes have been cherry-picked onto the production servers as they became available to improve the Belgingur weather forecast page on https://belgingur.is/ which suddenly had to be migrated to the latest code for reasons out of our hands.

### Enhanced Forecast Basemaps

Forecast maps for Iceland are now featuring more visible ice caps and the island outline, and the rest of the world has improved visibility of the country borders.

### Less angry Wind Plots

The colours in the wind pots were faded out significantly to not hide terrain and coastlines in Icelandic winter storms.

## Atelier Plot Progress

The new, still-in-progress Atelier plots had their alignment to the basemap improved, but there is still an error of up to one forecast cell.

The Atelier servers are now run as multiple processes, each of which is still asynchronous, for better peak performance.
