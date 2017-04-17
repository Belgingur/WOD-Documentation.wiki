# System description

The backbone of the ISOR-Belgingur forecasting system (called WOD – Weather On Demand) is the [WRF-Chem atmospheric model](http://ruc.noaa.gov/wrf/WG11), with a number of in-house customizations. Initial and boundary data are taken from the [Global Forecasting System (GFS)](http://www.emc.ncep.noaa.gov/index.php?branch=GFS) operated by the [National Oceanic and Atmospheric Administration (NOAA)](http://www.noaa.gov) in USA. Operational forecasts use cycling of a number of parameters, mainly deep soil and surface fields. This is done to minimize spin-up effects and to ensure proper book-keeping of hydrological fields such as snow accumulation and runoff, as well as the constituents of various chemical parameters.

The WOD system can be used to create conventional short- to medium-range weather forecasts for any location on the globe. The WOD system can also be used for air quality purposes (e.g. dispersion forecasts from volcanic eruptions) and as a tool to provide input to other modelling systems, such as hydrological models. A
wide variety of post-processing options are also available, making WOD an ideal tool for creating highly customized output that can be tailored to the specific needs of individual end-users.

# The Weather On Demand Architecture

The design philosophy of the WOD system embraces the open source philosophy. This makes it possible to update, scale out and deploy the system without having to worry about licensing fees. The system code is written in Python and uses many scientific libraries from the NumPy package. It is run on clusters of Linux machines, uses PostgreSQL and nginx webservices. The system code is event driven; processes wait until they get an event from an external source before they do any kind of processing at all. That is, we don’t have to wait until we are certain
of a particular process can take place because we know exactly when the conditions for said process to take place are fulfilled. This also means that throughput can be added as needed to handle increased workload. The main
components of the system are shown below.

[[img/System-Description_main-components.png]] 

> *Schematic of the main components of the WOD system.*

In the figure,
 - red lines indicate data being written 
 - green lines show data being read
 - blue lines represent messages being sent
 - blue boxes show individual tasks within the WOD system. 
 - cylinders are data stores; to the left is the meta-data database and to the right is the shared file-system.
 - black boxes represent components of the WOD system that perform specific tasks, such are running the weather model (i.e. Modeller) or create weather charts (i.e. Plotter). These are described further below. 


# Components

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

A **Conductor** that has an XML-RPC API for internal use only, which is called by the external WOD API and other services in the system. The Conductor tasks are:
- Keep a priority queue of Tasks in the database and hands out tasks to workers who request them.
- Create Tasks when notified that a Job has been submitted.
- Create Tasks in response to progress on the Job.
- Listen for new weather data becoming available and trigger Schedule instances to create Job instances as needed.
- Listens on a separate port for HTTP requests and responds with a plethora of diagnostics metrics for monitoring. This also causes the Conductor to write its status to the logs.

A **Modeller** that polls the Conductor for Tasks for running the weather model and notifies it on progress and completion. In general there may be one or two modellers per host where the cores are distributed between them.

A **Plotter** that polls the Conductor for Tasks for generating weather plots and notifies it on completion. Each plotter uses a single core and the number of plotters run is equal to the number of cores assigned to plotting.

The **GFS Fetcher** is usually launched by the cron daemon. It downloads weather data from NOAA as it becomes available, converts it into a format suitable for the WRF-Chem weather model and notifies the Conductor.

# Configuration

The configuration for all components is loaded from files in `/etc/wod/troupe.yml`. This configuration is used to override the default values found in `troupe/src/config/defaults.yml` in the WOD project directory. This file also describes each available option.

Config values can contain `${variable_name}` tokens which will be replaced by the value of the named variable.

# The Weather On Demand Executables

For an up-to-date list of executable in the WOD system, enter the program folder `~/git` and execute `find . executable –type f –name ‘*.py’`. The full usage of each is given by passing the –help argument to the command. Here, we give a short description of the purpose of each command to avoid duplication:

# Services

- `~/git/api/api_server.py` Runs the WOD API.
- `~/git/conductor/conductor.py` Runs the Conductor.
- `~/git/modeller/model_worker.py` Runs a Modeller, the –cores
argument limits the number of cores assigned to each forecast run.
- `~/git/plotter/plot_worker.py` Runs a Plotter.

# Processing Steps

- `~/git/gfs/fetcher.py` Fetches the GFS input data, be default the most recent analysis and forecast is downloaded. Using the –analysis argument allows the user to download a GFS analysis and forecast that is not the most recent one.
- `~/git/modeller/steps/cycle_state.py` Cycles state from the WRF-Chem model output to the input for a subsequent simulation.
- `~/git/modeller/process_job.py` Runs all, or some, of the pre-processing and modelling steps of a job. Does no plotting and needs the WOD database with meta-data.
- `~/git/plotter/generate_plots.py` Generates all, or some, plots for a job or wrfout-file. Can both be run with, or without, input from the WOD meta-data database.

# Triggers

[[img/System-Description_triggers.png]]

> *The WOD system’s interaction with external systems*
 
 The WOD system’s API handles communications with external web clients. These can both be used to visualize weather charts created by the Plotter or to launch new types of forecasts. In that case, the API informs the Conductor about the new job, which in turn notifies a Plotter to run the forecast. The Conductor also delivers information on job process to the RabbitMQ. The RabbiMQ informs the Trigger on job progress. The Trigger can then be used to execute specific post-processing taks, e.g. extracting a set of point forecasts from chosen forecasts. The Trigger in turn sends messages to the RabbitMQ on it’s progress, this can in turn create a new set of triggers sent back to the Trigger (e.g. converting the format of the point forecasts from csv files to xml files).

The Triggers are connected by a RabbitMQ message bus and can be run remotely. The Triggers are unable to interfere with core system processing of the WOD system. If the Trigger goes down the messages queue up. The Trigger run custom post-processing jobs once a specific Job is done. These can e.g. be specialized plots,
point forecasts or customized output used as input for other decision support software, e.g. in the renewable industry, be it hydro or wind. The Trigger can also be used to trigger another job once it has completed a specific task. Importantly, the Trigger can give external (i.e. as not part of the WOD system) post-processing
software access to model output.

# Job life cycle

[[img/System-Description_job-lifecycle.png]]

> *Life-cycle of a typical WOD job.*
 
Note that the Job is not considered done until all plot task have been finished. In this case, the forecast consists of two domains. See text for further description.

In the figure, time runs from left to right and the processes are as follows:
1. **GFS Fetcher** has fetched 48 hours of data and sends a message to the
Conductor
1. **Conductor** sees that a Schedule record needs 48 hours of global weather
data and clones the prototype Job with updated date fields
1. **Conductor** creates Model Task for the Job and puts in the queue
1. Model Task waits in queue until it reaches the front of the queue and ...
1. an idle **Modeller** requests a Model Task from the **Conductor** and is assigned
the one for the Job in question
1. **Modeller** works on the Model Task, writes a frame of model output and
sends a message notifying the **Conductor**
1. **Conductor** creates a Plot Task for each PlotSet for which there is new data
and places them in the queue
1. Each Plot Task waits in the queue until it reaches the front of the queue and
...
1. an idle **Plotter** requests a Plot Task from the Conductor and is assigned the
one for our Job
1. The above steps are repeated until the Plot Task is completed
1. The Job is marked as completed
1. The Schedule is update with the new last-completed Job
