**This page lists client-visible changes introduced in the [2020-fugloy](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F24) release on 2020-05-11**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## Improved [Point-Forecast Plot](https://wod.belgingur.is/api/v2/ui/#/plot-point) APIs

### Optional Features

Point-forecast plot APIs now support an `include=` argument which takes a comma-separated list of arguments [as documented in here](https://wod.belgingur.is/api/v2/ui/#/plot-point/get_plot_point_upstream__upstream__latlon__lat___lon___plot___img_fmt_)

**Examples:**
- [`include=now`](https://wod.belgingur.is/api/v2/plot/point/upstream/rap/latlon/47.605,-122.349/meteogram.svg?include=now) Show the current time as a vertical line
- [`include=analysis`](https://wod.belgingur.is/api/v2/plot/point/upstream/rap/latlon/47.605,-122.349/meteogram.svg?include=analysis) Show the data of the analysis used for the forecast
- [`include=tech`](https://wod.belgingur.is/api/v2/plot/point/upstream/rap/latlon/47.605,-122.349/meteogram.svg?include=tech) Show a number of technical labels

### Time-zones

Previously all plots showed the time axis in GMT. Now, the appropriate time-zone for that particular point is used by default. It can be overridden by setting the `tz=` argument either to a numeric offset from `UTC` or the name of a time-zone.

**Examples:**
- [Default Time-Zone](https://wod.belgingur.is/api/v2/plot/point/upstream/global-gfs-1/latlon/16.7834,96.1667/duration/36/hours/meteogram.svg?include=tz) is UTC+6.5 in Yangon.
- [`tz=0`](https://wod.belgingur.is/api/v2/plot/point/upstream/global-gfs-1/latlon/16.7834,96.1667/duration/36/hours/meteogram.svg?include=tz&tz=0) shows UTC
- [`tz=America/Bogota`](https://wod.belgingur.is/api/v2/plot/point/upstream/global-gfs-1/latlon/16.7834,96.1667/duration/36/hours/meteogram.svg?include=tz&tz=America/Bogota) uses the current time-offset for Bogotá.

### Translations

Previously all plots were shown in English. They are now shown in the the first available language in the list constructed from:
- The `lang` query parameter of the URL as a two-letter code
- The `Accept-Language` HTTP header, which a browser will set form the user's list of preferred languages
- English

Currently the supported languages as `en` for English, `is` for Icelandic, `pt` for Portuguese and `pl` for Polish.

Examples:
- [Default Language](https://wod.belgingur.is/api/v2/plot/point/upstream/rap/latlon/64.135,-21.877/meteogram.svg) uses whatever your browser is set to
- [`lang=is`](https://wod.belgingur.is/api/v2/plot/point/upstream/rap/latlon/64.135,-21.877/meteogram.svg?lang=is) shows Icelandic
- [`lang=pt`](https://wod.belgingur.is/api/v2/plot/point/upstream/rap/latlon/64.135,-21.877/meteogram.svg?lang=pl) shows Portuguese

## Widget Map Improvements

The static maps used by the [Trellis](https://wod.belgingur.is/widgets/meteo-1/demo/) and [Meteo](https://wod.belgingur.is/widgets/meteo-1/demo/) weather widgets have been greatly improved.

In addition, custom configurations can now use different [Mapbox styles](https://www.mapbox.com/gallery/) or even a URL to a custom map image that fits the forecast bounds exactly.

