**This page lists client-visible changes introduced in the [2021-dranga](https://github.com/Belgingur/WOD/issues?utf8=%E2%9C%93&q=project%3ABelgingur%2F37) release on 2021-03-03**

See also:
- [[Getting started with WOD APIs]]
- [API Documentation and UI](https://wod.belgingur.is/api/v2/ui/)
- [[WOD API Change Logs]] for other releases

## Observations from Umhverfisstofnun

We are now routinely importing observations on air quality as well as weather (of uncertain accuracy) which is available as the `is.ust` provider in the APIs. They can be seen along with other observations available for Iceland in the experimental [Williwaw](https://wod.belgingur.is/scratch/williwaw/) application.

## More specific job-listing API 

There is a new [POST API for listing jobs](https://wod-ci.belgingur.is/api/v2/ui/#/meta/post_meta_job_list) which takes into account a number of temporal attributes such as the range of analysis dates, and whether a point or range in time is contained within or overlaps the period of the job. This can avoid having to make large listings and local filtering of the results.
