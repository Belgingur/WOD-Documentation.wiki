**This page lists client-visible changes introduced in the [2020-albigna](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F34) release on 2021-01-14**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## Upstream Forecasts Plots and Data Grids

#### Plots

- The Atelier plotting API and the [Trellis Widget](https://wod.belgingur.is/widgets/trellis-1/demo/) now support plotting from the GFS and CFS upstream forecasts in addition to our own WOD forecasts.
- In theory they also support GEFS and GWES but there are no plot types which make use of the additional variables in those forecasts so this is unlikely to be configured.

#### Data Grids

To support this, the [Data Grid](https://wod.belgingur.is/api/v2/ui/#/data-grid) API can now return data from the upstream forecasts:
- `upstream/global-gfs`
- `upstream/global-gfs-1`
- `upstream/global-cfs`

The API also supports data from:
- `upstream/rap`
- `upstream/global-gefs`
- `upstream/global-gwes`

However it does _not_ currently support `upstream/cosmo`

## Plot Improvements

Various other improvements have been made to plotting in both upstream forecasts and WOD forecasts.

#### Precipitation plots
- The frost-line can optionally be shown on precipitation plots
- The pattern used to indicate snow or sleet is now animated
- The pattern used to indovate lightning is not much clearer as well as animated

#### Overlay-grid proportions

The proportions in the overlay grids have been improved where the forecast grid is not evenly proportioned in the display projection. This especially affects forecasts at high latitudes and the new upstream forecasts on their lat/lon grids.

#### Place-holder images

Previously the Trellis Widget would freeze on the last working plot if an incorrect plot was requested or the forecast didn't exist. This should rarely happen, but now a place-holder image will be shown in these cases rather than a misleading image.

## Observation Quality Control

**TBD**

