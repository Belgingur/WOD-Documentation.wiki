**This page lists client-visible changes introduced in the [2020-lombok](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F30) release on 2020-10-26**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## Soil Moisture at Depth

We have added the `soil_moisture_at_depth` variable, which mirrors the `soil_moisture_at_surface` variable but returns the value at the lowest soil level of the model which is generally about 1.5m but can vary.

There is also a new plot with the corresponding name.

## Re-Implementing Plotting of Weather Charts

Much work has gone into porting legacy plots to our new Atelier plotting framework. This makes the plotting enormously faster so we can plot on-demand rather than ahead-of-time which again means that we can make available many more plots without having to commit computing resources to them.

This code has been deployed to the production servers, but **not configured for use** by any of the production forecasts. However, the progress can be seen in the [Demo Configuration](https://wod.belgingur.is/widgets/trellis-1/demo/).

## Improved Forecast Name Translation

Also the implementation of translation forecast names has been updated to support different weather charts at different heights without needing each combination to be explicitly listed for each language in the source code. Any feedback on the new translations is welcomed, **especially the French translation** which we don't currently have in-house competence in. But neither do we have production deployments in French.

## Improvements of the Historical Data of Veðurstofa Íslands
### New Variables
`cloud_area_fraction` and `visibility_in_air` in synoptic data and `wind_speed_max` in synoptic and automatic data are now supported and will be available in the API by the end of the week.
### Corrected `lwe_precipitation_rate` in Historical Synoptic Data
The data for `lwe_precipitation_rate` was previously erroneously saved as `lwe_precipitation_sum`, which is now corrected and the new version of the data will be available in the API by the end of the week.
