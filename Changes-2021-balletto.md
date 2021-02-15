**This page lists client-visible changes introduced in the [2020-balleto](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F35) release on 2021-01-28**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## Wave Plots

There are two new plots for wave data which work with the GWES upstream forecast:
- `wave_height`
- `wave_period`

Additionally the `wind_at_10m_agl` plot also works for GWES forecasts and together these make the `ocean` plot list. This is all visbile on [belgingur.is](https://belgingur.is)

## Plot Improvements

- `lwe_precipitation_sum.tok` and other precipitation plots use a scale, requested by our Brazilian partners [Tempo OK](https://www.tempook.com/), which works well for 24h precipitation.
- `wind_at_850hPa.mslp` and other wind plots show mean sea-level pressure lines

## Meteo Widget Improvements

There is now less empty space above the temperature curve on the meteogram graph. With the previously enforced 30% empty space plus the effects of trying to select a scale that fits the entire data series and is in nice round numbers, the empty space was often as much as 50%.
