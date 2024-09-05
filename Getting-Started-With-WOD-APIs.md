# Table of Contents

- [Overview](#overview)
    - [API Updates](#api-updates)
    - [Contacting Belgingur](#contacting-belgingur)
- [Accessing the APIs](#accessing-the-apis)
    - [Authentication](#authentication)
    - [Tracing and Debugging](#tracing-and-debugging)
    - [Rate Limiting](#rate-limiting)
- [Point-Forecast APIs](#point-forecast-apis)
    - [Forecast Types and references](#forecast-types-and-references)
    - [Forecast Domains](#forecast-domains)
    - [Forecast Response meta-data](#forecast-response-meta-data)
    - [WOD Variables](#wod-variables)
    - [Multi-point requests](#multi-point-requests)
    - [Point-Plotting APIs](#point-plotting-apis)
- [Observation APIs](#observation-apis)
- [Meta-data APIs](#meta-data-apis)
- [Data Archives](#data-archives)
    - [Archive Metadata](#archive-metadata)
    - [Retrieve Weather Archive Data](#retrieve-weather-archive-data)
    - [Retrieve Weather Archive Data (CSV Format)](#retrieve-weather-archive-data-csv-format)

# Overview

The Weather On Demand (WOD) System, supported by [Belgingur ehf](https://belgingur.eu/), comes with a set of APIs suitable for many different applications and integrators. 

WOD System deployments can either be hosted by Belgingur or at customer premises. If you have a local deployment, please replace the hostname, forecast references and geographic points below with ones suitable for your deployment.

The primary WOD API server hosted by Belgingur is **[wod.belgingur.is](https://wod.belgingur.is/api/v2/ui/)** and all examples will use that. There is also [`wod-ci.belgingur.is`](https://wod-ci.belgingur.is/api/v2/ui/) which is used for development and testing pre-release features.


### API Updates

The WOD System is usually updated every 2-3 weeks and the hosted API server is then updated with the new version. At customer premises, the update schedule depends on the agreement in place with Belgingur.

WOD Versions are named by the year and then a code-name for the release chosen so that alphabetic and chronological orderings are the same, for example `2019-lhotse`(current release) and `2019-marmalada` (next release).

There are [[WOD API Change Logs]] where those changes in each release which are of interest to integrators are listed. This includes **breaking changes** as well as **deprecations** which will result in breaking changes later, so it is worth scanning through with each release. A notification is sent out on the [WOD API Operations](https://groups.google.com/forum/#!forum/wod-operations) list when an update is made.


### Contacting Belgingur

For more information about the WOD System, licensing or getting access to the WOD APIs hosted by Belgingur, please e-mail us at belgingur@belgingur.eu

In addition we have a [mailing-list for operational issues or significant updates](https://groups.google.com/forum/#!forum/wod-operations) where you can apply for membership.



# Accessing the APIs

The WOD APIs are based on [OpenAPI 3.0](https://swagger.io/specification/). This means that there is a [specification](https://wod.belgingur.is/api/v2/openapi.json) for the API which can be used by [client tools](https://swagger.io/tools/open-source/) and code generators to access the API.

One such tool is the **[WOD Swagger UI Page](https://wod.belgingur.is/api/v2/ui/)** which is based entirely on the specification. It is the primary way for integrators to access documentation about the API including the full list of APIs and the detailed documentation of each one. This document only covers high-level concepts.

Now would be a good time to open the UI and look at the available API functions.

Once you're familiar with the APIs, another common way to access them is with the [curl tool](https://curl.haxx.se/docs/tooldocs.html) or directly in a web browser. The Swagger UI shows both the URL and the curl command corresponding to each call that it makes so variants of it can be repeated on the command-line.

```
$ curl https://wod.belgingur.is/api/v2/ping
{"detail":"401 Unauthorized: No authorization token provided","status":401,"title":"Unauthorized","type":"about:blank"}
```

It can be helpful to pipe the API response though a utility such as [`jq`](https://stedolan.github.io/jq/) to make it more readable. In later examples the output may be shown as if it had been passed through `jq` and the headers dumped:

```
$ curl --dump-header /dev/stderr -s https://wod.belgingur.is/api/v2/ping | jq .
HTTP/2 401
server: nginx/1.16.0
date: Tue, 27 Aug 2019 11:46:59 GMT
content-type: application/problem+json
content-length: 120
www-authenticate: Basic realm="WOD"
access-control-allow-origin: *

{
  "detail": "401 Unauthorized: No authorization token provided",
  "status": 401,
  "title": "Unauthorized",
  "type": "about:blank"
}
```


### Authentication

Most API end-points require authentication to access. The only exceptions are APIs accessed by web applications running on end-user's machines and we are working on a token-based approach to restricting access even there. The previous example shows what happens when APIs are accessed without credentials.

Credentials are in the form of a `cient_id` and a `client_key`, either using HTTP Basic Authentication or by passing those credentials in the `WOD-Auth` header as `client_id:client_key`.

Assuming that the environment variables `client_id` and `client_key` have been set, then both of these curl commands will call the simple `ping` API:

```
$ curl -H "WOD-Auth: $client_id:$client_key" https://wod.belgingur.is/api/v2/test/ping
{"pong": "bouncy"}
```
```
$ curl --user "$client_id:$client_key" https://wod.belgingur.is/api/v2/test/ping
{"pong": "bouncy"}
```

In later examples we will omit the authentication as it is entirely repetitive.

The [`auth_info` API](https://wod.belgingur.is/api/v2/ui/#/testing/get_test_auth_info) shows the access settings for the current client. The API UI page documents the response.


### Tracing and Debugging

Each WOD API response includes certain custom headers which are useful for identifying any problems.

* `x-wod-cache-status: MISS` indicates whether the request could be served from the server's HTTP cache. In this case it couldn't, but other values include `HIT` and `EXPIRED`.
* `x-wod-request-id: 24e5066bba994d9b` is the unique ID of this request which allows Belgingur to link it to any problems or processing that was caused by this request. It will also be linked with the `client_id` in the logs.
* `x-wod-version: 2019-katla#93fe070` gives the exact version of the WOD code that the server is running. It shows the release name (or `master` when running a development version) as well as the code version hash in case the code was updated without changing the release name (especially on `master`). The release names are constructed to be in alphabetical order over time.

When getting in touch with Belginur about any API problems, please include these headers if at all possible.


### Rate Limiting

To protect Belgingur's servers from abuse we primarily ask that integrators keep in mind that certain requests can place a very large load on the servers, particularly if they require calculations to be performed on large 3D model output variables.

In addition to this we have implemented rate-limiting of requests so that if requests are made in a tight loop the API will go through these steps:

1. Perform an initial burst of 10 operations as fast as possible
1. Perform the next 40 operations at a rate of 5r/s
1. Perform the next 200 operations at a rate of 1r/s
1. Start rejecting requests exceeding 20r/min

The request counts may be adjusted and assume that there is no network latency or processing time involved. In reality it takes a while for a single loop to fill the request queue. If you worry that your use-case may run into any of these restrictions, please be in touch about finding or creating a more efficient way to achieve your goal.

This shows a request being rejected after multiple concurrent processes have been hitting the server for a while:
```
HTTP/2 429
server: nginx/1.16.0
date: Tue, 27 Aug 2019 12:44:32 GMT
content-type: application/json
content-length: 232

{
  "status": 429,
  "title": "Too Many Requests",
  "detail": "There has been a suspiciously high number of requests from your IP address: xxx.yyy.zzz.www. Please wait and try again or use more efficient API calls.",
  "type": "about:blank"
}
```



# Point-Forecast APIs

There is a number of APIs for accessing weather forecast data and the complete list is in the [WOD Swagger UI](https://wod.belgingur.is/api/v2/ui/). Here we will discuss only the high-level concepts required to understand and use the specific API end-points.

The examples given will be for variants of the [all-domain single-point forecast end-point](https://wod.belgingur.is/api/v2/ui/#/data-point/get_data_point__forecast_type___forecast___domain__latlon__lat___lon__vars__vars___fmt_) to forecast for Belgingur HQ in Reykjavík and we will use the `@meteogram` variable list. See the the section on [meta-data APIs](#meta-data-apis) for how to find other forecasts to query and [WOD Variables](#wod-variables) for other variables to return.


### Forecast Types and references

The WOD System works with 3 types of forecasts and certain APIs expect a forecast type to be specified:

#### Schedule

A `schedule` is a forecast run in the WOD System and scheduled to repeat regularly. This can happen every 6 hours, daily or weekly depending on the schedule's configuration. Referencing the schedule causes the WOD APIs to produce the latest available data for any forecast job (see below) that has been run from this schedule or even to combine an on-going job, for the absolute latest data, with an earlier completed job for longer reach. The details depend on the particular API.

Example: https://wod.belgingur.is/api/v2/data/point/schedule/natlantic-10-2/all/latlon/64.132,-21.873/vars/@meteogram.json

#### Job

A `job` is a single forecast run either manually or, more often, from a `schedule` being triggered. When the example above was written, the meta-data for the response showed (at `sections[1].job`) that one of the jobs contributing to it was `20190826-221312-19cfdfb7dfe0` so we use that for the following example:

Example: https://wod.belgingur.is/api/v2/data/point/job/20190826-221312-19cfdfb7dfe0/all/latlon/64.132,-21.873/vars/@meteogram.json

#### Upstream

An `upstream` forecast is one that the WOD System acquires from external sources and makes available through the WOD APIs. It depends on the particular deployment which upstream forecasts are configured but `global-gfs` is commonly available.

As of this writing, the upstream point-forecast APIs are not as complete as the ones for returning WOD forecast data and in particular fewer variables are available.

Example: https://wod.belgingur.is/api/v2/data/point/upstream/global-gfs/latlon/64.132,-21.873/vars/air_temperature_at_2m_agl,wind_speed_at_10m_agl.json


### Forecast Domains

WOD forecasts are often configured with multiple nested **domains**, where higher-resolution domains are embedded in larger and/or longer-lasting domains. These domains are then numbered from `1` for the largest domain.

In many APIs, data can be requested from a particular domain, or for `all` domains, in which case data is taken from the highest-resolution domain containing the point and combined with data from outer domains as needed.

**Examples:**
- https://wod.belgingur.is/api/v2/data/point/schedule/natlantic-10-2/all/latlon/64.132,-21.873/vars/@meteogram.json
- https://wod.belgingur.is/api/v2/data/point/schedule/natlantic-10-2/1/latlon/64.132,-21.873/vars/@meteogram.json
- https://wod.belgingur.is/api/v2/data/point/schedule/natlantic-10-2/2/latlon/64.132,-21.873/vars/@meteogram.json


### Forecast Response meta-data

The responses contain extensive meta-data showing exactly where the data is taken from including the model resolution and the source for the upstream weather data used.

This example shows a running forecast with data taken from domain 2 of the new job at 2.5km resolution, then domain 2 of an older job and finally domain 1 of the older job at 12.5km resolution.
```
"sections": [
  {
    "domain": 2,
    "job": "20190918-044808-5c3a5c65f6c8",
    "model": {
      "name": "WRF",
      "publisher": "Belgingur",
      "publisher_url": "http://belgingur.eu/",
      "resolution": "2.5 km",
      "time_step": 60
    },
    "output_range": [0, 38],
    "running": true,
    "schedule": "brazil-a",
    "timestamps": {
      "analysis": "2019-09-18T00:00:00+00:00",
      "domain": {"end": "2019-09-23T00:00:00+00:00", "start": "2019-09-18T00:00:00+00:00"},
      "spinup": 180
    },
    "upstream": {
      "name": "GFS",
      "publisher": "NOAA",
      "publisher_url": "https://nomads.ncep.noaa.gov/cgi-bin/filter_gfs_0p25.pl",
      "resolution": "0.25°",
      "time_step": 180
    }
  },
  {
    "domain": 2,
    "job": "20190917-044016-10fb4b4f00fc",
    ...
    "output_range": [39, 93],
    "running": false,
    "schedule": "brazil-a",
    ...
  },
  {
    "domain": 1,
    "job": "20190917-044016-10fb4b4f00fc",
    "model": {
      "name": "WRF",
      "publisher": "Belgingur",
      "publisher_url": "http://belgingur.eu/",
      "resolution": "12.5 km",
      "time_step": 60
    },
    "output_range": [94, 225],
    "running": false,
    "schedule": "brazil-a",
    "timestamps": {
      "analysis": "2019-09-17T00:00:00+00:00",
      "domain": {"end": "2019-09-27T12:00:00+00:00", "start": "2019-09-17T00:00:00+00:00"},
      "spinup": 180
    },
    ...
  }
],
```

Each `section` in the above has an `output_range` showing which steps in the output data each section's meta-data applies to. So the three sections are for steps 0..38, 39..93 and 94..225 respectively.


### WOD Variables

Atmospheric conditions and other state is described by a number of **variables** in the WOD System. This state includes obvious things like temperature, wind-speed and humidity, as well as less obvious ones including solar zenith angle and posix time.

There are APIs in the [`data-meta`](https://wod.belgingur.is/api/v2/ui/#/data-meta) section to list the variables available in various contexts. The simplest of these lists all variables known to the WOD API server (excluding some low-level ones of little interest to integrators). It returns a very long list of variables and some meta-data about each.

```
$ curl https://wod.belgingur.is/api/v2/data/meta/variables
{
  "context": {},
  "variables": {
    ...
    "air_apparent_temperature_at_2m_agl": {
      "decimals": 2,
      "description": "Apparent temperature at 2m using wind-chill or heat-index as appropriate",
      "max": 163.83,
      "min": -163.83,
      "type": "number",
      "units": "C"
    },
    "air_density": {
      "decimals": 4,
      "description": "Specific weight of air",
      "max": 2.1844,
      "min": 0,
      "type": "number",
      "units": "kg m-3"
    },
    ...
  }
}
```

However, only a subset of these variables will be available for a particular forecast and this may change over time as we shrink the forecast data for long term storage. For this reason there are also more specific APIs.

```
$ curl https://wod.belgingur.is/api/v2/data/meta/variables/schedule/natlantic-10-2/2
{
  "context": {
    "domain": 2,
    "job": "20190916-100823-118a8c7f095b",
    "schedule": "natlantic-10-2"
  },
  "variables": {
    ...
    "air_apparent_temperature_at_2m_agl": {
      "cost": 8,
      "decimals": 2,
      "description": "Apparent temperature at 2m using wind-chill or heat-index as appropriate",
      "max": 163.83,
      "min": -163.83,
      "type": "number",
      "units": "C"
    },
    "air_density": {
      "cost": 101,
      "decimals": 4,
      "description": "Specific weight of air",
      "max": 2.1844,
      "min": 0,
      "type": "number",
      "units": "kg m-3",
      "vertical": true
    },
    ...
  }
}
```

Notice that this response adds a `context` section to tell us what forecast it applies to, and that each variable has a `cost` field indicating how much effort it takes for the server to produce that variable. The cost depends heavily on which variables are stored for the particular forecast and which need to be calculated on the fly, so it is not available in the earlier call. If you find yourself making frequent requests for expensive variables, perhaps talk to Belgingur about optimising access to that variable.

The `@meteogram` argument in the point-forecast API calls in the examples above can now be replaced with an explicit list of variables.

Example: https://wod.belgingur.is/api/v2/data/point/schedule/natlantic-10-2/all/latlon/64.132,-21.873/vars/air_temperature_at_2m_agl,wind_speed_at_10m_agl,solar_irradiance_tracked.json

#### Units

The units for each variable are specified in the same way as in the WRF model output with a space separated list of `unit±power` to indicate the product of those units to those powers. So `kg m-2` means kg/m²

#### Native WRF Variables

In addition to the WOD variable names, the WRF variables can also be queried directly, even though we don't list them explicitly with the available variables. So this request will work but not be nearly as useful:

https://wod.belgingur.is/api/v2/data/point/schedule/natlantic-10-2/all/latlon/64.132,-21.873/vars/T2,U10,V10,GLW.json

#### Derived Variables

Many WOD variables are simply aliases for variables that are output directly by the WRF model, such as `relative_humidity_at_2m_agl`, which is the exact same thing as the `RH2` variable from WRF. However, most variables are derived from other variables in variously complex ways. The simplest form is `air_temperature_at_2m_agl` which is derived from the `T2` WRF variable but the units are changed from `K` to `°C`. A somewhat more complex example is `wind_from_direction_at_10m_agl` which is derived from the `U10`, `V10`, `SINALPHA` and `COSALPHA` variables from WRF. Other variables have much more complex derivations via multiple intermediate variables and certain variables have multiple alternative derivations depending on which input variables are available.

#### Variable Levels and Interpolation

You will have noticed that many of the variable names end with something like `_at_2m_agl` which means that the variable describes conditions at 2 meters above ground level. The full list of such suffixes, for some number `n`, is:

- `_at_{n}m_agl` for meters above ground level
- `_at_{n}ft_agl` for feet above ground level
- `_at_{n}m_asl` for meters above sea level
- `_at_{n}ft_asl` for feet above sea level
- `_at_{n}hPa` for a particular pressure level
- `_at_{n}z` for a particular sigma level in model output

Some of these variables are stored or calculated directly at that level and will be listed in the variables available for a particular forecast. Other variables are available as **3D variables** and need to be **interpolated** onto the particular level. In that case the variables will be listed without any level in the name and with `vertical=true`.

Variables can't be interpolated to levels below the lowest sigma level, the height of which depends on the particular forecast configuration and atmospheric conditions, usually about 20-40m. To see the exact height, request the `geopotential_height_at_0z` variable.

Note that interpolating variables on the fly is an expensive operation which is reflected in the cost attribute of the 3D variable that they would be interpolated from.



## Multi-point requests

There are APIs which require more arguments passed to them than can fit in the URL and so the arguments need to be POSTed in. An example of this is the [multi-point forecast API](https://wod-ci.belgingur.is/api/v2/ui/#/data-point/post_data_point__forecast_type___forecast___domain__multipoint__fmt_). This example shows how to do this with the `curl` utility.Note 

Example:
```
curl -X POST --header 'Content-Type: application/json' -d '{"variables":["air_temperature_at_2m_agl","lwe_precipitation_rate"],"points":[{"lat":64.132,"lon":-21.873,"ref":"Belgingur-HQ"},{"lat":64.649,"lon":-17.534,"ref":"Bárðabunga"}]}' 'https://wod.belgingur.is/api/v2/data/point/schedule/natlantic-10-2/2/multipoint.json'
```

The output is too large to show here.



## Point-Plotting APIs

Very often the reason for requesting a point-forecast is to plot a meteogram or a wavegram or similar. In the [`plot-point`](https://wod.belgingur.is/api/v2/ui/#/plot-point) section there are APIs to download the plots directly either as SVG or PNG images.

Examples:
- https://wod.belgingur.is/api/v2/plot/point/schedule/natlantic-10-2/all/latlon/64.132,-21.873/meteogram.svg
- https://wod.belgingur.is/api/v2/plot/point/upstream/global-gwes/latlon/-35,16.5/spread_wavegram.svg

Just be careful that the particular forecast needs to have the enough variables to generate the plot, so a wavegram can't be plotted from an atmospheric forecast.



# Observation APIs

The WOD APIs also give access to weather observations at certain weather stations in the [`observations`](https://wod.belgingur.is/api/v2/ui/#/observations) section

This example lists all weather stations in Reykjavík, Iceland:
```
$ curl https://wod.belgingur.is/api/v2/observation/station/bounding_box/bottom_left/64,-22.5/top_right/64.2,-21.5/data.json
{
  "bounding_box": {
    "bl_lat": 64,
    "bl_lon": -22.5,
    "tr_lat": 64.2,
    "tr_lon": -21.5
  },
  "stations": [
    {
      "hag": null,
      "has": 61,
      "lat": 64.13,
      "lon": -21.9,
      "name": "BIRK",
      "provider_ref": "madis.other-mtr",
      "ref": "madis.other-mtr.birk",
      "ref_wmo": null
    },
    {
      "hag": null,
      "has": 139,
      "lat": 64.0855,
      "lon": -21.8198,
      "name": "D2431",
      "provider_ref": "madis.aprswxnet",
      "ref": "madis.aprswxnet.d2431",
      "ref_wmo": null
    },
    {
      "hag": null,
      "has": 25,
      "lat": 64.0024,
      "lon": -22.2298,
      "name": "Reykjanesbraut",
      "provider_ref": "is.vegagerdin",
      "ref": "is.vegagerdin.14",
      "ref_wmo": 4822
    },
    ...
  }
}
```

This gives a `lat,lon` position for each station and a `ref` value which is used to refer to the station in all APIs and configurations. Some will have an ID with the [World Meteorlogical Organisation](https://public.wmo.int/en) and other meta-data documented in the [TODO#: Swagger Model]().


We can now build an API request for observation data from one of these stations:

```
$ curl https://wod.belgingur.is/api/v2/observation/data/is.vegagerdin.14/vars/air_temperature,wind_speed/dates/2019-09-01,2019-09-02/data.json?frequency=180
{
  "created_at": "2019-09-17T18:22:08.203557+00:00",
  "data": {
    "air_temperature": [
      7.787,
      5.631,
      6.639,
      7.903,
      8.63,
      9.57,
      9.41,
      7.32,
      7.469
    ],
    "wind_speed": [
      4.546,
      0.904,
      6.183,
      4.44,
      4.74,
      3.894,
      5.615,
      2.796,
      4.088
    ]
  },
  "end_date": "2019-09-02T00:00:00+00:00",
  "start_date": "2019-09-01T00:00:00+00:00",
  "station_ref": "is.vegagerdin.14",
  "time": [
    "2019-09-01T00:00:00",
    "2019-09-01T03:00:00",
    "2019-09-01T06:00:00",
    "2019-09-01T09:00:00",
    "2019-09-01T12:00:00",
    "2019-09-01T15:00:00",
    "2019-09-01T18:00:00",
    "2019-09-01T21:00:00",
    "2019-09-02T00:00:00"
  ]
}
```

Notice that the variable names do not have surface information attached to them. Instead, the station has a `hag` attribute for height above ground. If missing we assume the standard levels of 2m AGL, 10m AGL or surface depending on the variable. The full list of observation variables is documented on [each API itself](https://wod-ci.belgingur.is/api/v2/ui/#/observations/get_observation_data__station__vars__vars__dates__start_date___end_date__data_json).



# Meta-data APIs

Many APIs take a schedule or job arguments. These are the `ref` values of the corresponding objects which can be discovered by calls in the [meta](https://wod.belgingur.is/api/v2/ui/#/meta) sections.

The most useful of these simply lists the active schedules in the system. The command below retrieves that list and extracts only the `ref` field from each of them. Note that this list is not static, that not all these schedules are production worthy and that access controls may change. You should select a schedule to use in cooperation with Belgingur.

```
$ curl https://wod.belgingur.is/api/v2/meta/schedule | jq '.[].ref'

"uganda-9-3"
"tls-9-3-1"
"sweurope-pt-10-2"
"sweurope-10-2"
"senegal-9-3"
"samoan-islands-9-3"
"samerica-cfs00"
"nweurope-5-1"
"natlantic-10-2"
"moz-12-4"
"manila-9-3"
"island-volcano-3"
"island-5-1-42s-unstable"
"island-5-1"
"fogo-volcano-5"
"fiji-9-3"
"cook-islands-9-3-1"
"centraleurope-10-2"
"cebu-camotes-9-3"
"brazil-b-10day"
```

Another frequently used meta-data API lists the available jobs for a given schedule. Those jobs can then be used to request data from these older forecasts.:
```
$ curl https://wod.belgingur.is/api/v2/meta/schedule/natlantic-10-2/jobs?page_limit=5 | jq 'map({job:.ref, analysis:.analysis})'
[{
    "job": "20190917-222010-1f46e9524204",
    "analysis": "2019-09-17T18:00:00+00:00"
},{
    "job": "20190917-161801-22b606f346f3",
    "analysis": "2019-09-17T12:00:00+00:00"
},{
    "job": "20190917-100816-72b22d6afb25",
    "analysis": "2019-09-17T06:00:00+00:00"
},{
    "job": "20190916-220903-f1f2ba3ce0b5",
    "analysis": "2019-09-16T18:00:00+00:00"
},{
    "job": "20190916-160938-148bf33e4889",
    "analysis": "2019-09-16T12:00:00+00:00"
}]
```

If you don't use `jq` to extract particular fields then there is a lot of additional information returned about each schedule and job.




# Data Archives

The **Data Archives** endpoints provide access to historical weather data. These endpoints allow you to retrieve weather information for specific locations, time ranges, and variables from archived datasets. This is particularly useful for research, historical comparisons, or analysis of past weather patterns.

## Archive Metadata

The **Archive Metadata** endpoint provides information about the available weather data archives. This includes the variables available in each archive and the time ranges they cover. This is typically the first endpoint you’ll interact with when trying to retrieve archived weather data.

### Endpoint
`GET /data/archive/meta`

### Description
- **Purpose**: Retrieve metadata for available weather archives.
- **Response**: Returns a list of archives with descriptions, available variables, and the time ranges they cover.

### Example Request
```bash
curl https://wod.belgingur.is/api/v2/data/archive/meta
```

### Example Response
```json
{
    "archive": [
      {
        "ref": "carra",
        "description": "The Belgingur-CARRA archive is a sub-set of the C3S Arctic Regional Reanalysis (CARRA) dataset, containing three-hourly short term forecasts of various surface meteorological variables at 2.5 km horizontal resolution. For more information on the full CARRA dataset see https://doi.org/10.24381/cds.713858f6",
        "variables": [
          "XLAT",
          "XLONG",
          "wind_from_direction_at_10m_agl",
          "wind_speed_at_10m_agl",
          "relative_humidity_at_2m_agl",
          "specific_humidity_at_2m_agl",
          "air_temperature_at_2m_agl"
        ],
        "times": {
          "start": "1991-01-01T00:00:00",
          "end": "2023-12-31T21:00:00",
          "interval": "3h"
        }
      },
      {
        "ref": "icebox",
        "description": "Within the framework of the Icebox (https://www.statnett.no/en/about-statnett/innovation-and-technology-development/our-prioritised-projects/icebox/) research project, led by Statnett in Norway, a one-hourly data set of weather in Iceland has been created. The data span from September 1990 to near-present and are created by dynamically downscaling the ERA5 re-analysis data using the WRF-Chem atmospheric model, run at 2 km horizontal resolution.",
        "variables": [
          "XLAT",
          "XLONG",
          "air_apparent_temperature_at_2m_agl",
          "air_temperature_at_2m_agl",
          "cloud_area_fraction"
        ],
        "times": {
          "start": "1990-09-01T00:00:00",
          "end": "2024-04-02T00:00:00",
          "interval": "1h"
        }
      }
    ]
}
```

---

## Retrieve Weather Archive Data

The **Retrieve Weather Archive Data** endpoint allows you to fetch historical weather data for a specific geographical location (latitude/longitude), time range, and weather variables. You can choose the format in which the data is returned, such as JSON or CSV.

### Endpoint
`GET /data/archive/{archive}/latlon/{lat},{lon}/vars/{vars}/dates/{start_date},{end_date}.{pf_fmt}`

### Parameters:
- **archive**: The name of the archive (e.g., `carra`).
- **lat**: The latitude of the location you want weather data for.
- **lon**: The longitude of the location you want weather data for.
- **vars**: Comma-separated list of variables to retrieve (e.g., `air_temperature_at_2m_agl,wind_speed_at_10m_agl`).
- **start_date**: The start date of the data (in ISO-8601 format).
- **end_date**: The end date of the data (in ISO-8601 format).
- **pf_fmt**: The format of the response (e.g., `json`, `csv`).

### Example Request (JSON Format)
```bash
curl https://wod.belgingur.is/api/v2/data/archive/icebox/latlon/64.1578,-21.8648/vars/air_temperature_at_2m_agl,wind_speed_at_10m_agl/dates/2020-10-01,2020-10-02.json
```

### Example Response (JSON Format)
```json
{
    "archive": "icebox",
    "lat": 64.1578,
    "lon": -21.8648,
    "data": {
      "air_temperature_at_2m_agl": [
        3.18,
        3.35,
        3.33,
        3.37,
        3.89,
        3.59
      ],
      "wind_speed_at_10m_agl": [
        6.16,
        6.01,
        6.39,
        7.37,
        7.03,
        7.48
      ]
    },
    "time": [
      "2020-10-01T00:00:00+00:00",
      "2020-10-01T01:00:00+00:00",
      "2020-10-01T02:00:00+00:00",
      "2020-10-01T03:00:00+00:00",
      "2020-10-01T04:00:00+00:00",
      "2020-10-01T05:00:00+00:00"
    ]
}
```

---

## Retrieve Weather Archive Data (CSV Format)

You can also request archived data in CSV format by changing the response format from `.json` to `.csv`.

### Example Request (CSV Format)
```bash
curl https://wod.belgingur.is/api/v2/data/archive/icebox/latlon/64.1578,-21.8648/vars/air_temperature_at_2m_agl,wind_speed_at_10m_agl/dates/2020-10-01,2020-10-02.csv
```

### Example Response (CSV Format)
```
time,air_temperature_at_2m_agl,wind_speed_at_10m_agl
2020-10-01T00:00:00,3.18,6.16
2020-10-01T01:00:00,3.35,6.01
2020-10-01T02:00:00,3.33,6.39
2020-10-01T03:00:00,3.37,7.37
2020-10-01T04:00:00,3.89,7.03
2020-10-01T05:00:00,3.59,7.48
```
