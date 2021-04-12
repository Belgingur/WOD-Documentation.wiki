**This page lists client-visible changes introduced in the [2021-fimbul](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F39) release on 2021-04-12**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## Bifacial Solar Panels

We already have a number of solar-power variables which return the expected amount of available solar energy for a solar panel in a particular alignment to attempt to convert:
 - `solar_irradiance_horizontal`
 - `solar_irradiance_horizontal_tracked`
 - `solar_irradiance_tilted`
 - `solar_irradiance_tilted_tracked`
 - `solar_irradiance_tracked`

In order to support clients deploying bifacial solar panels we have now added a `_rear` and `_bifacial` version of each of those returning respectively the amount of available energy on the rear face of a panel and the total available for both faces. This results in the following variables:
 - `solar_irradiance_horizontal_rear`
 - `solar_irradiance_horizontal_bifacial`
 - `solar_irradiance_horizontal_tracked_rear`
 - `solar_irradiance_horizontal_tracked_bifacial`
 - `solar_irradiance_tilted_rear`
 - `solar_irradiance_tilted_bifacial`
 - `solar_irradiance_tilted_tracked_rear`
 - `solar_irradiance_tilted_tracked_bifacial`
 - `solar_irradiance_tracked_rear`
 - `solar_irradiance_tracked_bifacial`

We expect integrators to use the plain and the `_rear` versions of those variables as input to their own power conversion curves and perhaps the `_bifacial` for visualizing the available power. For this purpose we have added Bifacial and Rear versions of the Solar Irradiance plots.

## Observation Stations Imports

We are now importing observations from the [Icelandic Met Office](https://en.vedur.is/) which are not shown on their web pages.

For those pushing observations to us we have made warnings about unknown stations more informative.

## Moving away from PlotSets

We have long since deprecated the use of PlotSets. These belong to Domains which belong to Jobs which often spring from Schedules and would pre-generate specific plots for specific areas. Instead, the newer Atelier architecture will generate plots on-demand for whichever area is configured in the Trellis widget... and its upcoming successor.

The specific changes we have now made to the APIs are:
- Creating a job will no longer create a PlotSet covering each domain with a default list of plots.
- Configuring a forecast in the [Trellis Widget](https://wod.belgingur.is/widgets/trellis-1/demo/) which doesn't correspond to a PlotSet and has no `area` section will default to showing the same area that the default PlotSet previously covered.

