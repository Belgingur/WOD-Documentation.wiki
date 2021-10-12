**This page lists client-visible changes introduced in the [2021-jostedalen](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F45) release on 2021-10-11**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## Returning quality-controled observations

Observations APIs will now return observations that have been quality controlled by Belgingur (where applied). 

## Returning Quality Control scores

Observation APIs now allow to request quality control scores of the observations. The scores are requested as a separate variable, named `qc_{variable_name}`. The returned scores vary from -50 to +40. -50 means the observations failed range test and aren't credible. Higher negative values or 0 mean passed range test but failed other tests. 0 is also the score when the accompanying value is null. Wind speed, pressure and temperature variables can get the maximum score of +40, while the other variables can get the maximum of +30. In the case of MADIS provider, the scores are imported from the provider and range from -9 to +31. For details about variables that undergo quality control, see [Observation API variables documentation](https://wod.belgingur.is/api/v2/ui/#/observations/get_observation_data__station__vars__vars__dates__start_date___end_date__data__fmt_).
