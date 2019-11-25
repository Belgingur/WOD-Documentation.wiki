**This page lists client-visible changes introduced in the [2019-pikes](https://github.com/orgs/Belgingur/projects/16) release on 2019-11-25**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## Access Controls

We have increased the granularity of access controls to the WOD APIs. A client record in our database now has these new attributes:
- `observations` flag which gives access to the APIs listing weather stations and returning observation data.
- `point_forecast` flag which gives access to the APIs for making point forecasts
- `interpolate` flag which gives access to variables in point forecasts which require vertical interpolation to be performed on the fly. The APIs can return e.g. wind-speeds at any height. When this flag is set to false, 3D variables are only accessible at pre-optimised heights.
- `raw_wrfout` flag which gives access to the original un-optimised WRF model output files. When this flag is set to false, only pre-optimised variables are accessible.
- `access_tags` is a list of tags attached to the client. Assuming that the client has access to the given API, then they can access a forecast if either the forecast has the `public` tag or if the client and the forecast share at least one tag.

The initial configuration after this release is deployed allows the exact same operations as before but we will be slowly changing them to fit what agreements each client has made with Belgingur.
