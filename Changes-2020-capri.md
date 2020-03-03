**This page lists client-visible changes introduced in the [2020-capri](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F21) release on 2020-03-04**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## More Observation Coverage

We are now importing MADIS observations from over 25000 stations covering the entire globe.
This data is available through the usual [observations APIs](https://wod.belgingur.is/api/v2/ui/#/observations).

## Meteo Widget Updates

#### Upstream forecasts in Meteo Widget

We can now show upstream forecasts such as GFS in the [Meteo Widget](https://wod.belgingur.is/widgets/meteo-1/demo/) and multiple forecasts can be created for the same forecast, such as the multiple GFS regions in the demo

#### Bug Fixes

Icons for "fair skies" were erroneously  shown as "clear skies".