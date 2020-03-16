**This page lists client-visible changes introduced in the [2020-dragonera](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F22) release on ????-??-??**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## New field in the multi-point forecast response
Multi-point forecast API now has `metadata` field being an array indexed by `metadata_index`. Each element of the array has `expected_end` field describing on what timestamp this particular forecast is expected to finish. Each element of the array can also have `first_stale_time` field which tells the first time from an old forecast when the new forecast is running and data is replaced by the more recently produced. `metadata[i].first_stale_time` replaces `first_stale_time[i]`. The `first_stale_time` array is now deprecated and is scheduled to be removed on April 27, 2020.

## Deprecated API fields
`first_stale_time` array in the multipoint forecast API is now deprecated and is scheduled to be removed on April 27, 2020.