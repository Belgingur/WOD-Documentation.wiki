The production WOD database is named wod and is hosted on the virtual machine named service. To log on to the database do `psql –h service.DOMAIN.?? –U wod where DOMAIN.??` is the domain name and ending of the virtual machine service. A similar connection can also be created in e.g. [pgAdmin3[(http://www.pgadmin.org/).

A list of useful WOD SQL commands is given in the User Manual part of this document.

The main database tables are depicted in Figure 3, a more detailed meaning of
each column is given in the text.

[[img/Database_schematic.png]] 

> *Schematic of the WOD Database*

In general, the top-level ID-numbers are cascaded down the hierarchy. The unique ID-number of the Schedule becomes the sch_id (or schedule_id) of the corresponding Job. This Job in turn has an ID-number that becomes the job_id number of it’s corresponding Domain. Again, the Domain has a unique ID-number that becomes the dom_id of it’s corresponding Plot_set. Note that the ID's are purely for internal database use, i.e. to link together various database transactions. See text for further description of individual columns
of the database.

# Tables

Here we describe each table of the database and the meaning of each column.

## schedule

Each record corresponds to a scheduled modelling job, whether it is currently active or not. It also corresponds to the class Schedule indata_model/schedule.py where more details can be found.

#### Identifiers

| field | description
| ----- | -----------
| `id` | ID used only internally in the database
| `ref` | Externally visible reference value for this job. It is generally chosen by a human
| `created` | Timestamp when the schedule was created

#### Configuration

| field | description
| ----- | -----------
| `prototype_id` | When the schedule is triggered, create a new job by copying the one with this ID
| `period_offset` | New job should generate useful data for the period starting this long after the analysis time
| `period_length` | New job should generate useful data for this long a period. The array can have a period for each domain of the job
| `recurrence` | A rule describing for which analyses to trigger expires Timestamp when the schedule should stop triggering. Recurrence rules are given as segments separated by `+`, each of which is given as `WEEKDAY:HOURS` where the weekday is either a two-letter name or `*` and hours is either a comma separated list of numbers or `*`.

**Recurrence examples:** 
- `*:*` triggers for all analyses every day.
- `*:12+MO:00` triggers on the noon analysis every day as well as the midnight analysis on Mondays.

#### Priority:

| field | description
| ----- | -----------
| `pri_base` | Pass this base priority to new jobs
| `pri_slope` | Pass this priority slope to new jobs | 

#### Progress:

| field | description
| ----- | -----------
| `lc_job_id` | ID of last Job created from this Schedule which has completed lt_job_id If one or more Jobs are in progress from this Schedule, the ID of the on that is furthest progressed. Otherwise equals lc_job_id
| `lt_analysis` | The last analysis for which the Schedule was triggered or rejected based on its recurrence rule

## job

Each record corresponds to a modelling job, whether it is currently executing,
failed, or completed. It also corresponds to the class Job in
`troupe/src/data_model/job.py` where more details can be found.

#### Identifiers

| field | description
| ----- | -----------
| `id` | ID used only internally in the database ref Externally visible reference value for this job. It is generated as a timestamp, a dash, and random characters.
| `title` | Human-readable title of the job
| `user` | The user-name of the person who requested this job
| `client_id` | Reference to the Client application which requested this job
| `schedule_id` | A reference to the Schedule which the Job was created from or `NULL` if this is a stand-alone job

#### Settings

| field | description
| ----- | -----------
| `type` | The name of the job type. It corresponds to a folder in `wod.git/troupe/src/data_model/job_types` or `/wodroot/job_types` for custom types. 
| `public` | Not currently used

#### Data Used

| field | description
| ----- | -----------
| `analysis` | Timestamp indicating the global analysis used as input to this job

#### Priority

| field | description
| ----- | -----------
| `pri_base` | The base priority of this job. Often inherited from Schedule
| `pri_slope` | Increase in priority per hour that Job is unprocessed
| `pri_boost` | Additional priority for this job

#### Progress

| field | description
| ----- | -----------
| `submitted` | Timestamp when the job was submitted
| `last_update` | Timestamp when the job meta-data was last updated completed Timestamp when the job was completed or NULL if ongoing or failed
| `scrubbed` | Whether the job has been scrubbed
| `scrub_time` | Timestamp when the job is/was scheduled to be scrubbed
| `phase` | The current phase of the job: `MODEL_PENDING=3`, `MODEL=4`, `PLOT=5`, `DONE=6` or negative if the job failed in the corresponding phase. Phases 1 and 2 are reserved for adding pre-processing phases.
| `st_done` | The number of completed processing steps for this job
| `st_total` | Total processing steps for this job

## domain

Each record corresponds to a modelling domain for a job. It also corresponds to
the class Domain in `wod.git/troupe/src/data_model/domain.py` where more details can
be found.

#### Identifiers

| field | description
| ----- | -----------
| `id` | ID used only internally in the database
| `job_id` | A reference to the Job that this Domain belongs to
| `n` | The index of the Domain within the Job. This corresponds to the WRF
domain index and starts at 1

#### Dimensions

| field | description
| ----- | -----------
| `cen_lat` | Latitude of the centre of the domain
| `cen_lon` | Longitude of the centre of the domain
| `res` | Resolution of domain grid in metres per cell
| `sz_sn` | South-North size of domain in cells
| `sz_we` | West-East size of domain in cells
| `pad` | Number of cells on each side to discard as padding

#### Time

| field | description
| ----- | -----------
| `start` | Beginning of the modelling period
| `stop` | End of the modelling period
| `st_len` | Model-step length in minutes
| `st_spinup` | Numer of steps to discard as spinup
| `st_done` | Number of steps which have been modelled so far

## plot_set

Each record corresponds to a set of plots created for a particular modelling domain in a job. It also corresponds to the class PlotSet in `wod.git/troupe/src/data_model/plot_set.py` where more details can be found.

#### Identifiers

| field | description
| ----- | -----------
| `id` | ID used only internally in the database
| `ref` | Externally visible reference value for this job. It is usually “full” for the PlotSet that corresponds to the entire Domain or chosen by a human.
| `dom_id` | A reference to the Domain that this PlotSet belongs to

#### Settings

| field | description
| ----- | -----------
| `plot_types` | Array of the names of the types of plots to generate. They must correspond to plots | registered in PlotRegistry found in `wod.git/troupe/src/plotter/registry.py`
| `plot_groups` | Array of the names of plot groups to generate plots from. They must correspond to group names associated with plots registered in PlotRegistry or be empty
| `plot_sizes` | list if sizes of plots to create in pixels
| `cen_lat` | Latitude of centre of plot area
| `cen_lon` | Longitude of centre of plot area
| `height` | Height of plot area (south-north) in metres
| `width` | Width of plot area (west-east) in metres

#### Progress

| field | description
| ----- | -----------
| `st_done` | Number of steps which have been plotted in the PlotSet
| `st_cons` | Number of consecutive steps which have been plotted in the PlotSet
| `st_ratio` | Number of steps in Domain which correspond to 1 step in the PlotSet
| `first_done` | Timestamp when first plot was completed or NULL if no plots are done
| `last_done` | Timestamp when last plot was completed or NULL if not all plots are done

## task

Each record corresponds to an atomic task to be performed by a worker process,
such as running the weather model or generating some plots. It also corresponds
to the class Task in `wod.git/troupe/src/data_model/task.py` where more details can be
found.

#### Identifiers

| field | description
| ----- | -----------
| `id` | ID used only internally in the database
| `type` | What needs to be done to fulfill the Task. `4=MODEL`, `5=PLOT` matching the Job phases.
| `step` | For task types where multiple steps are required (PLOT) this is the step being handled (plotted)
| `dom_id` | A reference to the Job that the Task is for
| `plot_set_id` | A reference to the PlotSet that the Task is for, if needed (PLOT)

#### Progress

| field | description
| ----- | -----------
| `submitted` | Timestamp when the Task was submitted to the queue
| `worker` | The name of the worker the Task has been assigned to or `NULL`
| `started` | When the Task was started by the worker
| `ended` | When the Task was completed or processing otherwise ended by the
| `worker` | The name of the worker the task has been assigned to or `NULL`
| `status` | Status of Task. `FAILED=-2`, `CANCELLED=-1`, `PENDING=0`, `RUNNING=1`, `DONE=2`
