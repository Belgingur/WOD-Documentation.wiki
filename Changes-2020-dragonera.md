**This page lists client-visible changes introduced in the [2020-dragonera](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F22) release on 2020-03-30**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## Statistical variables in GEFS forecasts

The upstream Global Ensemble Forecasting Systsem (GEFS) data now includes statistical variants of variables. Variables with a `.mean` suffix give the average value of the 20 ensemble members, the `.spread` variant gives the standard deviationf of the variable within the cluster and the plain version of the variable represents the control member.

All variables have both spread and mean available except for `wind_from_direction_at_10m_agl.spread` which can't be safely derived.

This data is [available as `global-gefs`](https://wod.belgingur.is/api/v2/data/point/upstream/global-gefs/latlon/65.55,-19.45/vars/air_temperature_at_2m_agl,air_temperature_at_2m_agl.mean,air_temperature_at_2m_agl.spread,wind_speed_at_10m_agl,wind_speed_at_10m_agl.mean,wind_speed_at_10m_agl.spread.json) on our production servers.

## New field in the multi-point forecast response

Multi-point forecast API now has `metadata` field being an array indexed by `metadata_index`. Each element of the array has `expected_end` field describing on what timestamp this particular forecast is expected to finish. Each element of the array can also have `first_stale_time` field which tells the first time from an old forecast when the new forecast is running and data is replaced by the more recently produced. `metadata[i].first_stale_time` replaces `first_stale_time[i]`. The `first_stale_time` array is now deprecated and is scheduled to be removed on April 27, 2020.

## Deprecated API fields

`first_stale_time` array in the multipoint forecast API is now deprecated and is scheduled to be removed on April 27, 2020.