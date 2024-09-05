## Overview
The **Belgingur WOD API** provides high-resolution and long-term weather forecasts and observational data from Belgingur’s models, upstream data sources, and various metadata endpoints. This documentation covers the endpoints available, their required parameters, and the response format.

The API allows for fetching:
- Forecast data for various weather variables.
- Archived historical weather data.
- Grid data for specific locations.
- Metadata and jobs related to weather forecasting.

## Base URL
```
https://wod.belgingur.is/api/v2/
```

## Authentication
### API Key
All API requests must be authenticated using an API key, which must be included in the `WOD-Auth` header.

Example request with authentication:
```bash
curl -H "WOD-Auth: <your_api_key>" https://wod.belgingur.is/api/v2/data/archive/meta
```

## Error Handling
The API returns standard HTTP status codes to indicate success or failure of a request:

- `200 OK`: Request successful.
- `400 Bad Request`: Invalid parameters or request format.
- `401 Unauthorized`: Missing or invalid authentication.
- `404 Not Found`: Resource not found.
- `500 Internal Server Error`: An internal error occurred.

---

## Endpoints

### 1. Metadata about Available Archives

**Endpoint**: `/data/archive/meta`  
**Method**: `GET`  
**Description**: Retrieves metadata about time ranges and available variables for each weather archive.

#### Responses
- **200 OK**: Archive metadata returned successfully.
- **401 Unauthorized**: Authentication is required for this operation.

---

### 2. Retrieve Weather Archive Data

**Endpoint**: `/data/archive/{archive}/latlon/{lat},{lon}/vars/{vars}/dates/{start_date},{end_date}.{pf_fmt}`  
**Method**: `GET`  
**Description**: Fetch historical weather data from the selected archive for a specific geographical point (latitude and longitude) over a specified date range.

#### Parameters:
- **Path Parameters**:
  - `archive` (string, required): Reference to the weather archive.
  - `lat` (number, required): Latitude of the desired location.
  - `lon` (number, required): Longitude of the desired location.
  - `vars` (string, required): Comma-separated list of variables (e.g., `air_temperature`, `wind_speed`).
  - `start_date` (string, required): Start date in ISO-8601 format (e.g., `2021-06-01T15:00`).
  - `end_date` (string, required): End date in ISO-8601 format (e.g., `2021-06-30T15:00`).
  - `pf_fmt` (string, required): Output format, either `json` or `csv`.

#### Responses:
- **200 OK**: Data retrieved successfully.
- **401 Unauthorized**: Requires authentication.
- **400 Bad Request**: Invalid or missing parameters.

---

### 3. Retrieve Gridded Forecast Data

**Endpoint**: `/data/grid/upstream/{upstream}/{analysis}/center/{lat},{lon}/size/{width}x{height}/{step}/vars/{vars}.json`  
**Method**: `GET`  
**Description**: Fetch gridded data from an upstream forecast at a specific step. The grid is centered at the provided lat/lon and has a size defined by width and height in meters.

#### Parameters:
- **Path Parameters**:
  - `upstream` (string, required): Reference of the upstream forecast source.
  - `analysis` (string, required): Analysis date in the format `YYYY-MM-DD_HH`.
  - `lat` (number, required): Latitude of the grid center.
  - `lon` (number, required): Longitude of the grid center.
  - `width` (integer, required): Grid width in meters.
  - `height` (integer, required): Grid height in meters.
  - `step` (integer, required): Forecast step index.
  - `vars` (string, required): Comma-separated list of forecast variables (e.g., `air_temperature`, `wind_speed`).

#### Responses:
- **200 OK**: Grid forecast data returned successfully.
- **401 Unauthorized**: Requires authentication.

---

### 4. Retrieve Point Forecast Data

**Endpoint**: `/data/point/upstream/{upstream}/latlon/{lat},{lon}/vars/{vars}.{pf_fmt}`  
**Method**: `GET`  
**Description**: Fetches forecast data for a specific location (latitude/longitude) for the provided variables.

#### Parameters:
- **Path Parameters**:
  - `upstream` (string, required): Reference to the upstream forecast.
  - `lat` (number, required): Latitude of the location.
  - `lon` (number, required): Longitude of the location.
  - `vars` (string, required): Comma-separated list of variables (e.g., `air_temperature`, `wind_speed`).
  - `pf_fmt` (string, required): Output format, either `json` or `csv`.

#### Responses:
- **200 OK**: Point forecast data returned.
- **401 Unauthorized**: Requires authentication.

---

### 5. Multi-point Forecast Data (POST)

**Endpoint**: `/data/point/upstream/{upstream}/multipoint.{pf_fmt}`  
**Method**: `POST`  
**Description**: Fetches forecast data for multiple geographical points. This is useful when requesting forecasts for more than one location.

#### Parameters:
- **Path Parameters**:
  - `upstream` (string, required): Reference to the upstream forecast.
  - `pf_fmt` (string, required): Output format, either `json` or `csv`.

- **Request Body**:
  - `points`: An array of objects representing the latitude and longitude for each point.
    - Example:
      ```json
      {
        "points": [
          {"lat": 64.14, "lon": -21.9, "ref": "Point1"},
          {"lat": 65.0, "lon": -20.5, "ref": "Point2"}
        ],
        "variables": ["air_temperature", "wind_speed"]
      }
      ```

#### Responses:
- **200 OK**: Multipoint forecast data returned.
- **401 Unauthorized**: Requires authentication.

---

### 6. Create a New Job

**Endpoint**: `/meta/job`  
**Method**: `POST`  
**Description**: Create a new job to start a forecast run based on specified criteria such as location, duration, and job type.

#### Request Body:
- **Fields**:
  - `title` (string, required): A human-readable name for the job.
  - `cen_lat` (number, required): Latitude of the forecast center.
  - `cen_lon` (number, required): Longitude of the forecast center.
  - `job_type` (string, required): The name of the registered job type.
  - `length` (integer, required): Length of the job in hours (minimum: 3).
  - `upstream_member` (integer): Ensemble member from the upstream forecast to use.

#### Responses:
- **201 Created**: Job created successfully.
- **401 Unauthorized**: Requires authentication.
- **400 Bad Request**: Invalid or missing parameters.

---

### 7. Retrieve Job List

**Endpoint**: `/meta/job/list`  
**Method**: `POST`  
**Description**: Retrieves a list of jobs based on search criteria such as domain, date, or status.

#### Request Body:
- **Fields**:
  - `domain` (integer): Domain index to filter jobs.
  - `running` (boolean): Filter running jobs only.
  - `schedule` (string): Filter by a specific schedule reference.
  - `overlaps_period` (object): Specify a period to filter jobs that overlap the period.

#### Responses:
- **200 OK**: List of jobs returned successfully.

---

### 8. Retrieve Observations Data

**Endpoint**: `/observation/data.{obs_fmt}`  
**Method**: `POST`  
**Description**: Fetch observations data for given stations, variables, start and end dates, and optionally the frequency in minutes.

#### Parameters:
- **Path Parameter**:
  - `obs_fmt` (string, required): Output format, either `json`, `csv`, or `ext.csv`.

- **Request Body**:
  - `stations` (array): List of station references.
  - `variables` (array): List of variables to fetch observations for.
  - `start_date` (string, required): Start date in ISO-8601 format.
  - `end_date` (string, required): End date in ISO-8601 format.
  - `frequency` (integer, optional): The frequency of output observations in minutes.

#### Responses:
- **200 OK**: Observations returned.
- **401 Unauthorized**: Requires authentication.

---

## Supported Variables

### Forecast and observation variables:
The API supports a wide range of forecast variables for different types of requests, including:

- `air_temperature`: Temperature of the air (°C).
- `road_temperature`: Temperature of the road (°C).
- `sea_surface_salinity`: Salinity at the sea surface (PSU).
- `sea_surface_temperature`: Temperature of the sea surface (°C).
- `dew_point_temperature`: Dew point temperature (°C).
- `wind_from_direction`: Wind direction (°).
- `wind_speed`: Wind speed (m/s).
- `wind_speed_of_gust`: Wind gust (m/s).
- `wind_speed_max`: Maximum wind speed in the period (m/s).
- `wind_speed_max_period`: Length of the period over which maximum wind speed was calculated (minutes).
- `lwe_precipitation_rate`: Liquid water equivalent precipitation rate (mm/h).
- `precipitation_period`: The duration of precipitation observation period (minutes).
- `air_pressure_at_sea_level`: Pressure at sea level (hPa).
- `air_pressure_at_surface`: Surface pressure (hPa).
- `relative_humidity`: Humidity percentage.
- `cloud_area_fraction`: Fraction of the sky covered by clouds (0 to 1).
- `visibility_in_air`: Visibility in meters.
- `downward_shortwave_flux`: Downward shortwave radiation flux (W/m²).
- `downward_longwave_flux`: Downward longwave radiation flux (W/m²).
- `upward_shortwave_flux`: Upward shortwave radiation flux (W/m²).
- `upward_longwave_flux`: Upward longwave radiation flux (W/m²).
- `mass_concentration_of_pm1_ambient_aerosol_in_air`: PM1 concentration in the air (µg/m³).
- `mass_concentration_of_pm2p5_ambient_aerosol_in_air`: PM2.5 concentration in the air (µg/m³).
- `mass_concentration_of_pm10_ambient_aerosol_in_air`: PM10 concentration in the air (µg/m³).
- `mass_concentration_of_hydrogen_sulfide_in_air`: Hydrogen sulfide concentration in the air (µg/m³).
- `mass_concentration_of_nitrogen_dioxide_in_air`: Nitrogen dioxide concentration in the air (µg/m³).
- `mass_concentration_of_sulfur_dioxide_in_air`: Sulfur dioxide concentration in the air (µg/m³).
- `mass_concentration_of_carbon_monoxide_in_air`: Carbon monoxide concentration in the air (µg/m³).
- And more…

---

## Terms of Use & Licensing
The API is governed by commercial proprietary licensing. Use of the API is permitted only under agreement with Belgingur. For exploratory access or other inquiries, contact [Belgingur](https://belgingur.eu/).

