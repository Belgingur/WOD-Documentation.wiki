**This page lists client-visible changes introduced in the [2020-iceland](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F27) release on 2020-07-23**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## Historical data from the Icelandic Meteorological Office to be available in the Observation API

Starting on August 1st, the Observation API will have available historical data, including synoptic observations dating back to 1979.

## Preliminary New Weather Charts

We are re-implementing the weather charts to be fast enough to be run on-demand which will reduce the load on our servers and allow us to make more different charts available for more different areas without having to pre-generate all of them.

Examples of these plots are available for the Iceland forecasts on the [Trellis Demo Page](https://wod.belgingur.is/widgets/trellis-1/demo/).

## Preliminary `data/grid` API:

There is a [preliminary `data/grid` API](https://wod-ci.belgingur.is/api/v2/ui/#/data-grid) which supplies the data for the new weather charts. However, it is also intended for integration with 3rd party systems and any feedback on it is welcome.
