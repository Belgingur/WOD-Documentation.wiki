**This page lists client-visible changes introduced in the [2020-kodiak](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F29) release on 2020-09-29**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases


## Improved Observation API

### Changes to Observation Import API
* `provider_ref`/ `aggregator_ref` at the top level replaces the `provider: {ref: }` structure
* It is now possible to provide `aggregator_ref` instead of `provider_ref`. Aggregator is a provider that collects data from other providers and redistributes this data. If, for a particular station being imported, it was impossible to implicitly find the provider (e.g. via stations added to Belgingur system prior to import), `provider_ref` can be added to each station.
* The response to the POST import request will now contain a list of warnings that made the data import problematic, if any.
* New observation variables are added to the list of possible imports: `visibility_in_air`, `cloud_area_fraction`, `wind_speed_max` and `wind_speed_max_period`. Full list of available variables and their descriptions can be found [here in the Schema tab](https://wod.belgingur.is/api/v2/ui/#/observations/post_observation_import).


### Integrated real-time observations from Veðurstofa Íslands

We are now providing the near-real-time observations for Icelandic stations owned by VÍ, which can be requested via the Observation API