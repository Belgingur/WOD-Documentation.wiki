**This page lists client-visible changes introduced in the [2020-okinawa](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F33) release on 2020-12-18**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## Improved Weather Chart Scales

- The extents of temperature and wind scales now vary with altitude and there is a new extreme-cold scale used only at high altitudes.
- The unit on accumulated precipitation scales has been corrected from mm/hr to mm

## Free-Form Plot Areas

- We have extended the Atelier plotting service to take plot-area dimensions in the URL rather than refer to a pre-existing PlotSet record in our database.
- This has been used in the Trellis widget to allow plot areas to be configured directly in the widget configuration

## Atelier Plotting Bug Fixes

- The final plot alignment issues have been corrected and the new plots now align perfectly with basemaps
- There was an issue with rate-limiting rules being applied to the Atelier plotting end-points and users getting 429 HTTP responses after scrolling fast through a few forecasts.
