**This page lists client-visible changes introduced in the [2020-cayambe](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F36) release on 2021-01-15**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## New Job Listing API

The new [`POST /meta/job/list`](https://wod-dev.belgingur.is/api/v2/ui/#/meta/post_meta_job_list) API allows more complex queries for WOD jobs. The most likely scenario would be to select from the results and pass the `ref` value to [APIs returning specific data](https://wod.belgingur.is/api/v2/ui/#/data-point/post_data_point__forecast_type___forecast___domain__duration__duration___duration_unit__multipoint__fmt_).