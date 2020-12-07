**This page lists client-visible changes introduced in the [2020-nauru](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F32) release on 2020-12-07**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## Improved New Plots

We continue to improve the new plotting service and we will be slowly replacing the legacy pre-generated plots with the new on-demand plots over the next few days or weeks, as well as deploying more plots.

- Positioning of plots on basemaps has been corrected
- Angular wind-streams, geopotential lines and pressure lines have been replaced with smooth Bézier curves.


## Scales for New Plots

- All the new plots now have corresponding scales available behind the `( i )` icon in the [Trellis Widget](https://wod-ci.belgingur.is/widgets/trellis-1/demo/) including on https://belgingur.is
- Scales have become more flexible, so the "Precipitation & Cloud Cover" scale can show parallel scales for rain and clouds.


## Better Ingestion of Observations from Veðurstofa Íslands

Near-real time data from Veðurstofa Íslands is now available for all the stations managed by the provider. This includes for example heat flux stations as well as manual stations.

## Updated Rapid Refresh Upstream Forecast

There was a sudden update to the Rapid Refersh forecast from NCAR which we have now tracked in our systems. No production integrations were affected.

The `upstream/rap` forecast now goes out to 51 hours for the 3Z, 9Z, 15Z, and 21Z forecasts but 21 hours otherwise.
