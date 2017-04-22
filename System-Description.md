The [ISOR](http://isor.is/)-[Belgingur](http://belgingur.eu) forecasting system is called Weather On Demand, or WOD for short. It is built around the [WRF-Chem atmospheric model](http://ruc.noaa.gov/wrf/WG11), with a number of in-house customizations. Initial and boundary data are taken from the [Global Forecasting System (GFS)](http://www.emc.ncep.noaa.gov/index.php?branch=GFS) operated by the [National Oceanic and Atmospheric Administration (NOAA)](http://www.noaa.gov) in USA. Operational forecasts use cycling of a number of parameters, mainly deep soil and surface fields. This is done to minimize spin-up effects and to ensure proper book-keeping of hydrological fields such as snow accumulation and runoff, as well as the constituents of various chemical parameters.

The WOD system can be used to create conventional short- to medium-range weather forecasts for any location on the globe. The WOD system can also be used for air quality purposes (e.g. dispersion forecasts from volcanic eruptions) and as a tool to provide input to other modelling systems, such as hydrological models. A
wide variety of post-processing options are also available, making WOD an ideal tool for creating highly customized output that can be tailored to the specific needs of individual end-users.

# WOD Architecture

The design philosophy of the WOD system embraces the open source philosophy. This makes it possible to update, scale out and deploy the system without having to worry about licensing fees. The system code is written in Python and uses many scientific libraries from the NumPy package. It is run on clusters of Linux machines, uses the PostgreSQL datbase and nginx web server among many other tools and libraries. The system code is event driven, meaning that processes wait for an external event before processing. This avoids both repeatedly checking if resources have become available for processing or having to pessimistically wait until we are certain that they are. This also means that throughput can be added as needed to handle increased workload.


[[img/System-Description_main-components.png]] 

> *Schematic of the main components of the WOD system.*

The figure above shows the main components of the WOD system. The meaning of the various shapes and colours are as follows:
 - red lines: data being written 
 - green lines: data being read
 - blue lines: messages being sent
 - blue boxes: individual tasks within the WOD system. 
 - cylinders: data stores, both relational database and networked file-system
 - grey boxes WOD system services that perform specific tasks, such are running the weather model (i.e. Modeller) or create weather charts (i.e. Plotter). These are described further below. 


# WOD Components

The WOD system is built around a database, large file systems, the WRF-Chem
weather model and it’s utilities, as well as several services developed by Belgingur.
The building blocks are:

An **[API](https://wod-uneca.belgingur.is/api/v2/ui/)** that communicates with external systems. Most notably it:
- Delivers job meta-data from the database.
- Delivers weather plots from the file-system.
- Delivers model output files from the file-system.
- Updates job meta-data in the database on behalf of clients.
- Notifies the Conductor if a client requests a job to run.

The API can be used to create Jobs and Schedules as well as trigger Schedules. It has a discoverable web interface and reads Job and/or Schedule meta-data, given the reference value for the object and it can also read weather images.

A **Conductor** that has an XML-RPC API, which is called by the external WOD API and other services in the system. The Conductor tasks are:
- Keep a priority queue of Tasks in the database and hands out tasks to workers who request them.
- Create Tasks when notified that a Job has been submitted.
- Create Tasks in response to progress on the Job.
- Listen for new weather data becoming available and trigger Schedule instances to create Job instances as needed.
- Listens on a separate port for HTTP requests and responds with a plethora of diagnostics metrics for monitoring. This also causes the Conductor to write its status to the logs.

A **Modeller** that polls the Conductor for Tasks for running the weather model and notifies it on progress and completion. In general there may be one or two modellers per host where the cores are distributed between them.

A **Plotter** that polls the Conductor for Tasks for generating weather plots and notifies it on completion. Each plotter uses a single core and the number of plotters run is equal to the number of cores assigned to plotting.

The **GFS Fetcher** is usually launched by the cron daemon. It downloads weather data from NOAA as it becomes available, converts it into a format suitable for the WRF-Chem weather model and notifies the Conductor.

# WOD Configuration

The configuration for all components is loaded from files in `/etc/wod`. This configuration is used to override the default values found in `troupe/src/config/defaults.yml` in the WOD project directory. That file also describes each available option.

Config values can contain `${variable_name}` tokens which will be replaced by the value of the named variable.

# WOD Executables

For a complete and up-to-date list of executable in the WOD system, enter the program folder `~/wod.git/troupe` and execute `find . -executable -type f -name '*.py'`. The full usage of each program is given by passing the `-help` argument to the command. The major ones will be run either through a system service or through a wrapper script and those will be described below.
 
## Services

The various WOD services are run through [systemd](https://www.freedesktop.org/wiki/Software/systemd/) and the service files are found in `/etc/systemd/system/wod_*.service`. You will need to know [basic systemd commands](https://www.howtogeek.com/216454/how-to-manage-systemd-services-on-a-linux-system/) to manage these services.

- `wod_troupe_conductor` runs the Conductor described above 
- `wod_troupe_modeller-NN` runs the Modeller described above. It is the `NN`th instance of the modeller on this particular host.
- `wod_troupe_plotter-00` runs the Plotter described above. It is the `NN`th instance of the plotter on this particular host.
- `wod_troupe_api_v2` runs the latest WOD Troupe API as described above
- `wod_troupe_api_v1` runs the legacy WOD Troupe API and will be removed
- `wod_truthy_api` runs the latest WOD Truthy API used to disseminate forecast accuracy information.
- `wod_trigger` runt the `Trigger` process as described later in this document.

## Scripts

The processing steps which are invoked periodically through cronjobs, or occasionally by hand, will have scripts in `/wodroot/bin`. The important ones are descibed below:

##### Data Ingestion

These scripts are run periodically for retrieving weather observations and global forecasts into the WOD system.

- `gfs_fetcher` gets the latest batch of global weather data from GFS and is usually run from `cron`. Run with `--help` for more details.
- `import_observations` gets the latest set of weather observations from MADIS and any other configured providers. It is usually run from `cron` and takes no arguments.
- `ungrib` runs [`ungrib.exe` from WPS](http://www2.mmm.ucar.edu/wrf/users/docs/user_guide/users_guide_chap3.html) after setting up the environment for it. This converts `grib2` files into a format suitable for WRF and is configured in a `namelist.wps` file in the current directory. This is usually run by the `gfs_fetcher` for each downloaded file.

##### Job Processing

These scripts are generally run by the Modeller as part of processing a particular job. They will be run from the appropriate sub-directory of the job's directory found in `/wodroot/jobs/{YEAR}/{MONTH}/{JOB.REF}/`, but can be used for ad-hoc modelling runs as well.

- `geogrid` runs [`geogrid.exe` from WPS](http://www2.mmm.ucar.edu/wrf/users/docs/user_guide/users_guide_chap3.html) after setting up the environment for it. This interpolates various terrestrial data sets to the model grids and is configured in a `namelist.wps` file in the current directory.
- `metgrid` runs [`metgrid.exe` from WPS](http://www2.mmm.ucar.edu/wrf/users/docs/user_guide/users_guide_chap3.html) after setting up the environment for it. This horizontally interpolates meteorological data onto the simulation domains and is configured in a `namelist.wps` file in the current directory.
- `real` runs [`real.exe` from WRF](http://www2.mmm.ucar.edu/wrf/users/docs/user_guide/users_guide_chap4.html#Real) after setting up the environment for it. This further pre-processes the environment data for the WRF model and is configured in a `namelist.input` file in the current directory.
- `wrf` runs [`wrf.exe` from WRF](http://www2.mmm.ucar.edu/wrf/users/docs/user_guide/users_guide_chap5.html) after setting up the environment for it. This finally runs the weather model and is configured in a `namelist.input` file in the current directory.
- `cycle_wrfout` transfers output state from a WRF model run to the input state of a later one. Run with `--help` for details.
- `process_job` runs all or some of the pre-processing and modelling steps of a job. Run with `--help` for details.
- `generate_plots` generates weather plots from the output of a job or from a specific wrfout file. Run with `--help` for details.

##### House Keeping

These scripts clean up old data.

- `gfs_cleaner` removes older GFS data. It takes an optional argument for how many batches to keep and defaults to 5. It is usually run from a cronjob.
- `nginx_clear_cache` removes all data from the web caches and reloads the `nginx` server. This can be useful if we have made configuration changes which we want to propagate to clients faster.

##### Runtime Wrappers

These scripts set up the environment for running various WPS, WRF or WOD components.

- `in-conda {ENVIRONMENT} {COMMAND}` activates the given [conda]() environment and runs command. Many of the earlier scripts call `in-conda truthy python ...`. Try `in-conda truthy bash` for an interactive session. 
- `in-mpi {CONFIGURATION} {COMMAND}` sets up the environment for [MPI execution](http://mpitutorial.com/tutorials/) and with the `machinefile` from `/etc/wod/machinefile-{CONFIGURATION}` if it exists. Many of the earlier scripts call something like `in-mpi wrf command.exe` or similar.
- `in-mpi-wrapper` is used for remote execution in MPI by the `in-mpi` script and sets up the runtime environment on each host. It is rarely run directly.

**[TODO](https://github.com/Belgingur/WOD/issues/203):** These commands should have wrapper scripts created for them.
- `~/wod.git/troupe/src/modeller/steps/cycle_state.py` Cycles state from the WRF-Chem model output to the input for a subsequent simulation.
- `~/wod.git/modeller/process_job.py` Runs all, or some, of the pre-processing and modelling steps of a job. Does no plotting and needs the WOD database with meta-data.
- `~/wod.git/plotter/generate_plots.py` Generates all, or some, plots for a job or wrfout-file. Can both be run with, or without, input from the WOD meta-data database.

# Integration

Integration with the WOD system can happen either through the published APIs, as we've seen before, or through post-processing scripts triggered by progress of particular jobs. 

[[img/System-Description_triggers.png]]

> *The WOD system’s interaction with external systems*

## APIs

**TODO:** Document full set of APIs on a separate page linked here.

## Triggers

The Conductor sends messages about job process to RabbitMQ, so arbitrary action can be taken in response. Most commonly, though, the desired action is to run post-processing and archiving scripts, so the WOD system has a Trigger service for this. It is configured by adding a configuration fragment file matching either `/wodroot/post_process/*/trigger.yml` or `/etc/wod/trigger.d/*.yml` in the format expected by Trigger. An example can be found in `/wodroot/post_process/point_forecast/trigger.yml` and also in the master config file at `/etc/wod/trigger.yml`.

Once a triggered job completes (or fails!) a message is sent back to RabbitMQ and further processing can be triggered on that message, (e.g. converting the format of the point forecasts from csv files to xml files).

# Job life cycle

[[img/System-Description_job-lifecycle.png]]

> *Life-cycle of a typical WOD job with two domains.*

The figure above shows database relation diagram combined with a timeline:
- Boxes and discs represent database entities.
- Blue arrows represent entity relationships.
- The top of the figure is a time-line with events noted. Those events are described in detail below.
- Discs are Task entities and the red lines show their lifetime along the time axis from creation to completion.
 
In the figure, time runs from left to right and the processes are as follows:
- **Prototype Created:** A prototype Job was created through the API at some time in the past.
- **Schedule Created:** A Schedule entry was created through the API to regularly re-run the prototype Job.
- **Schedule Triggered:**
    - **GFS Fetcher** has fetched 48 hours of data and sends a message to the
Conductor.
    - **Conductor** sees that a Schedule record needs 48 hours of global weather
data and clones the prototype Job with updated date fields.
    - **Condcutor** updates Schedule with the new last-triggered Job.
    - **Condcutor** sends a `submitted` message to **RabbitMQ**.
- **Modelling Starts:**
    - **Conductor** creates Model Task for the Job and puts in the queue.
    - Model Task waits in queue until it reaches the front of the queue and ...
    - an idle **Modeller** requests a Model Task from **Conductor** and is assigned
the one for the Job in question.
    - **Condcutor** sends a `model-start` message to **RabbitMQ**.
    - **Modeller** starts processing the Model Task.
    - **Modeller** now works on the Model Task for a while before any useful data is output.
- **Model Output:**
    - **Modeller** writes a time step with useful data.
    - **Modeller** sends a message notifying **Conductor**.
    - **Conductor** creates a Plot Task for each PlotSet for which there is new data
and places them in the queue.
    - **Condcutor** sends a `model-progress.d{nn}.{mm}` message to **RabbitMQ** for each domain `nn` where step `mm` has been written..
    - Each Plot Task waits in the queue until it reaches the front of the queue and
    - an idle **Plotter** requests a Plot Task from **Conductor** and is assigned the
one for our Job.
- **MO:** The above steps are repeated until the last model output is written.
...
- **Model Done:**
    - **Modeller** has written the last time step and now sends a message to **Conductor** that the Model Task is completed.
    - There remain Plot Tasks to process and the **Plotters** continue to work on them and request new ones until the last one is completed
- **Job Done:**
    - **Conductor** is notified of completion of the last Plot Task and noting this, marks the Job as complete.
    - **Conductor** updated Schedule with the new last-completed Job.
    - **Condcutor** sends a `done` message to **RabbitMQ**.

Notice that the Job is not considered done until all plot task have been finished.
