**This page lists client-visible changes introduced in the [2021-jostedalen](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F45) release on 2021-10-11**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## The Long Silence

We have not issued these change notifications for a good while now since we have been hard at work on changes which are not externally visible. We have updated the weather models, moved to new hardware in a more reliable data centre, added (3D) assimilation of observations into the initial state of the weather models and various other improvements preparing for more visible changes.

## Observation Quality Control (QC)

Belgingur now applies automatic quality-control processes to observations which don't already come with QC scores. There are value-range tests applied soon after observations are imported and change-over-time tests applied somewhat later. The details are still being tuned.

The QC (currently) vary from -50 to +40. -50 means the observations failed range test and aren't credible. Higher negative values or 0 mean passed range test but failed other tests or . 0 is also the score for missing values. Wind speed, pressure and temperature variables can get the maximum score of +40, while the other variables can get the maximum of +30. In the case of MADIS provider, the scores are imported from the provider and range from -9 to +31. For details about variables that undergo quality control, see [Observation API variables documentation](https://wod.belgingur.is/api/v2/ui/#/observations/get_observation_data__station__vars__vars__dates__start_date___end_date__data__fmt_).

### Observation QC Filtering 

[Observation APIs](https://wod.belgingur.is/api/v2/ui/#/observations) will now not return observations which have failed the QC check, meaning that their QC scores are below a fixed threshold. The determination is made on a per-value basis rather than rejecting the entire time-step.

### Returning QC Scores

[Observation APIs](https://wod.belgingur.is/api/v2/ui/#/observations) now optionally return QC scores of the observations. Where available, the scores are requested as a separate variable, named `qc_{variable_name}`.


## Streaming-CVS Observation API

The [Multi-point Observation API](https://wod.belgingur.is/api/v2/ui/#/observations/post_observation_data__fmt_) can return 3 types of responses:
- `.json` a significant amount lot of meta-data
- `.csv` with a single header line
- `.ext.csv` with all the meta-data from the JSON response encoded into `#`-commented header lines followed by CSV data.

Both of the `.csv` data formats will now stream the response so they start returning data sooner and can return much larger data-sets without running out of memory. A streaming client can be writing the first rows to disk while data is still being read from our databases. We have also simplified the `.ext.csv` data somewhat but the exact same values are there.
