# Database HowTo Guides

## HowTo connect to the Troupe Database

Many of the guidelets below require you to connect to the database. The simplest way to do that is to be a `sudo` user on the database server and run:
```
sudo -u postgres psql troupe
```


## HowTo submit a forecast

To create a new forecast in the WOD system it is simplest to log onto the
`https://wod.DOMAIN.TLD/wod/api/1.0/jobs` web page. Once logged on, the user needs to and click on the horizontal Submit bar. Leave the ref box empty as the system will automatically fill it in.

However, put something short and sensible in the title box and choose your
location (Lat/Lon) for the domain center. By default the forecast runs from the latest analysis so there is generally no need to fill in the start box. The format is `YYYY-MM-DDThh:mm:ss`. For testing purposes stick to short duration (i.e. length), six hours is usually sufficient.
 
 Finally, choose which forecast type you want to run. For a full list of available types, see the list under the `wod.git/troupe/src/data_model/job_types` directory on WOD.

## HowTo create a routine forecast

Find the Job that you want to schedule to run repeatedly on `https://wod.DOMAIN.TLD/wod/api/1.0/jobs`. Fill in the Schedule form:
- `period_length` is theduration of the forecasts to run
- `period_offset` is how many hours after the analysis date to creating useful data
- `ref` a meaningful name for the schedule, consisting of alphanumeric characters, `-` and `_`.

Now press the Schdule button.

## HowTo cancel a routine forecast

Connect to the `troupe` database and do the following:

#### List active schedules
```sql
SELECT *
FROM schedule
WHERE expires>now();
```

Note the `ref` value of the schedule you want to cancel.

#### Cancel routine forecast `foo`

```sql
BEGIN;
UPDATE schedule
SET expires=lt_analysis
WHERE ref='foo';
```

Not list the active schedules again and if it looks correct, issue `COMMIT;`

## HowTo see the latest plot sets in a schedule

Connect to the `troupe` database and then list the active schedules.

```sql
SELECT * from schedule where expires > now();
```

Note the `ref` of the schedule that you want to modify. Replace the `XXX` below with that value.

```sql
SELECT j.ref ||'.'|| d.n ||'.'|| ps.ref as path, j.id as jid, ps.*
FROM plot_set ps
JOIN domain d on ps.dom_id=d.id
JOIN job j on j.id=d.job_id
JOIN schedule s ON j.id=s.lt_job_id
WHERE s.ref='XXX'
ORDER BY d.n ASC, ps.width*ps.height DESC;
```


## HowTo delete and/or change plot_sets in WOD

First, connect to the `troupe` database, list the latest plot sets for the schedule and note the `id` of the plot_set you want to modify. Replace the `NNN` below with that value.

Once you have made any changes that you want, list the plot_sets again the list looks correct, and then `COMMIT;`

**To Delete:**
```sql
BEGIN;
DELETE FROM plot_set WHERE id=NNN;
```

**To Change `plot_types`:**
```sql
BEGIN;
UPDATE plot_set
SET plot_types='{cloud_cover_low,precipitation,precipitation_accumulated,precipitation_clouds,temperature,wind}', 
    plot_groups='{}'
WHERE id=NNN;
```

**To Move and/or resize a `plot_set`:**
```sql
BEGIN;
UPDATE plot_set
SET cen_lat=42.42, cen_lon=69.69,
    width=123000, height=234000
WHERE id=NNN;
```

After making any of these changes, you need to re-generate the plots for the affected `plot_sets`. Find the `path` value in out `plot_set` listing from before and replace the `PATH` below with that:

```bash
cd /wodroot/troupe/
sudo -u troupe /wodroot/bin/in-conda troupe python \
  src/generate_plots.py --replot --plot-set PATH
```

The changes shold now become visible on the web site (although you may need to clear the web server cache and the web client cache!) and once it looks correct, update the `schedule` to make the modified job the new prototype:

```sql
UPDATE schedule
SET prototype_id=lt_job_id
WHERE ref='XXX';
```

## HowTo change length of schedule forecasts

First, connect to the `troupe` database and list the active schedules:

```sql
SELECT * FROM schedule WHERE expires > now();
```

Locate the `ref` value of the schedule you are interested in and replace `XXX` below with that value. To change the the forecast so domain 1 goes for 7 days and domain 2 and all subsequent domains go for 72 hours, do:

```sql
BEGIN;
UPDATE schedule
SET period_length='{7 days, 72 ours}'
WHERE ref='XXX';

SELECT * 
FROM schedule 
WHERE ref='XXX';
```

If the changes look correct, run `COMMIT;`


## HowTo change the recurrence rules

```sql
UPDATE schedule 
SET recurrence='*:00,12'
WHERE ref='XXX';
```

## Some handy sql commands

List active schedules, with some details about the last triggered job

```
SELECT s.ref, s.lt_analysis, s.recurrence, s.pri_base, 
       j.submitted-j.analysis as submit_after,
       t.started-j.submitted as wait, t.ended-t.started as model_time
FROM schedule s 
JOIN job j ON j.id=s.lc_job_id 
JOIN task t ON t.job_id=j.id AND t.type=4
WHERE expires > now()
ORDER BY model_time DESC;
```

Columns:
- `submit_after` is the time between analysis time and job submission.
- `wait` is how much time passed from when the job was submitted until a modeller started running the forecast.
- `model_time` how long it took to run the forecast

gives us the following information

## HowTo work with clients in the database

**List current clients:**
```sql
SELECT * FROM client;
```

**Delete a client/user:**
```
BEGIN;

DELETE 
FROM client
WHERE ref=’name_of_client_you_want_to_remove’;

SELECT *
FROM client;
```

If everything looks OK, execute `COMMIT`.

**Change the password of a client/user:**
```
BEGIN;

UPDATE client
SET key=md5(‘wodsalt’||ref||’NEW-PASSWORD’)
WHERE ref=’name_of_client_you_want_to_update’;

SELECT *
FROM client;
```

If everything looks OK and the `key` value has changed, issue a `COMMIT;`.


# Conductor HowTo Guides

When a new forecast type has been created it is necessary to restart the WOD service on the wod virtual machine by doing sudo /etc/init/wod_restart by a user that has sudo-privileges on the machine. If it is only necessary to restart the WOD Conductor, simply do sudo restart wod_conductor, e.g. as user wod.

Also, it is necessary to restart the WOD service on all modeller machines. One needs to log on to all of them and execute sudo service wod_modeller-0 restart.

# Web Server HotTo Guids

## HowTo clean the web-server cache

Run `/wodroot/bin/nginx_clear_cache`

# Job Types HowTo Guides

## HowTo create a job_type

By default the WOD system comes with a number of pre-defined forecast types, of which the most commonly used are labeled `medium.1`, `medium.3`, and `medium.9`. Here, medium refers to the physical dimensions of the forecast domain, and the enumerator to the horizontal resolution of the grid; `1`, `3`, and `9` km, respectively. All forecast types are listed under the `wod.git/troupe/src/data_model/job_types` directory. 

Each forecast type directory contains the following template files:
- `meta.yml` describes the dimensions of model space and must correspond to the values in the templates. It also specifies the amount of padding around the edges of the domain, the number of steps of spinup and whether to enable volcanic modelling.
- `geogrid.tpl` becomes the `namelist.wps` file for running `geogrid.exe`
- `metgrid.tpl` becomes the `namelist.pws` file for running `metgrid.exe`
- `modeller.tpl` becomes the `namelist.input` file for running `real.exe` and `wrf.exe` from WRF.
- `iofields.txt` is referenced from `iofields_filename` and lists the variables to write to output files. 

The templates are interpreted using [jinja](http://jinja.pocoo.org/) with these variables available:
- `job` the job being deployed.
- `true_lat1`, `true_lat2` used to set up mercator coordinate systems.
- `geog_root` the geographic indormation root directory 
- `geog_table_path` the directory containign goegraphic information tables
- `model_dir` the directory in which the model will be run

We also have access to the special `per_dom` function which takes a list of values to use for the nested domains and then repeats the last one for all subsequent domains. E.g. `{{ per_dom(3,2) }} with 4 nested domains would result in the list `3,2,2,2` 

More information regarding run-time IO options of the WRF model can be [found on the UCAR servers](http://www2.mmm.ucar.edu/wrf/users/docs/user_guide_V3/users_guide_chap5.htm#Phys).

To create a new forecast type it is simplest to copy an existing job_type
directory and modify it to fit ones specific needs. Once a new forecast type has been created it is necessary to restart the WOD
service on the WOD machine:
```bash
sudo /etc/init/wod_restart
```
by a user that has true sudo-privileges, e.g. user sysop. If it is only necessary to restart the WOD Conductor, simply do `sudo restart wod_conductor`, e.g. as user wod.

## HowTo change job_type name in WOD

To change a job type name In `wod.git/troupe/src/data_model/job_types do:
```bash
git mv OLDNAME NEWNAME
git commit -m "Renamed OLDNAME job_type to NEWNAME"
```

Then redeploy. While that is running, log on to the `troupe` database and do
```sql
SELECT count(*)
FROM job
WHERE type='OLDNAME' ;

BEGIN;
UPDATE job set type='NEWNAME' where type='OLDNAME' ;
```

# Plotting HowTo Guides


It is possible to use the plot part of the WOD environment in command line mode. The following example works for `wod_dev@sindri.belgingur.is`:
```
cd git
. activate wod
plotter/generate_plots.py --help

python plotter/generate_plots.py
  --wrfout /riv/hawwa/2011-2012/wrfout_d02_2011-
12-07_12:00:00 
  --steps-to 1
  --plot-types wind,terrain
  --plot-sizes=400
  --geo /riv/hawwa/geo_emRAV/geo_em.d02.nc
  --margin=5 
  ---replot
```

# Post-processing: generating point forecasts

You can generate a point forecast from a single wrfout file, defining which variables and stations/points of interest you want your point forecasts for. The script will produce one point forecast file per station/poi, including timeseries for the defined variables and some metadata.

If you have collected observations and used linear regression procedure to generate
weights for point forecast, you can use a file with weights for the same forecast schedule as your wrfout file, containing weights for stations and components (variables) that you use. If a station/component is not found in a weights file, or if the weights file is not provided, a bilinear interpolation from the grid to the station's location would be performed. For the metadata about stations (location etc.) the script can use database table or, as the simplest case, a yaml file.

The minimum set up for a new point forecast generation procedure for a list of
stations/points of interest includes:

- preparing a yaml file with metadata about your locations the minimal set of keys for the metadata is: `lon`, `lat`, `id`, `name`, `ref`.
 
  The `ref` value is the reference that will be used in point forecast config file to indicate locations we want point forecasts for. Usually, refs are created by concatenating the initials of the provider, country and (a part of) station name, e.g. for Icelandic station "Reykjavik" of Vedurstofa Islands it is `vi.is.rvk`

- preparing a config (yaml) file describing variables and stations you want to use
for your forecast.

  The description for the config file entries can be found in `PointForecast/pf_template.yml`. The fields in a config file that you might want to use are: `station_metadata`, `poi_metadata`, `stations`, `poi`, `output_template`, `store_dir`, `spinup`.
  
  Use `station` when your locations are those you will have observations from, i.e. they are real observation stations. Otherwise, if you have a set of locations you just want your forecasts for, use `poi`.

  Your yaml files can have arbitrary names, but make sure you refer to them properly (as poi/station metadata and as --config when running the script).

- running the script for selected wrf output files or generate a trigger rule for
automatic generation of point forecasts after each wrfout producing job is done.
Running PointForecast/point_forecast.py --help will print the available parameters for running the point forecast.

  The components you can create a point forecast for can be: `temp`, `wind_speed`, `wind_dir`, `prec_rate`, `snow_ratio`, `pressure`, `mslp`, `humidity`, `rel_hum`, `total_clouds`, or any non-staggered, three-dimensional (`lat`, `lon`, `time`) variable that is present in a `wrfout` file.
  
### Step-by-step instructions of configuring point forecast generation and setting it up within a trigger rule.

1. Preparing your environment
If you haven't used anything from the WeatherHills system before, you have to make
sure it is properly set up. All you need is a virtual environment called weather_hills, that
should be available in a path similar to ~/anaconda/envs/weather_hills.

- Create your file with metadata about places you want your forecasts for. Make "ref"
values contain a common prefix indicating your country/organization. Save it as
locations.yml. The format of the file should be according to the example:
  ```
  - {id: 1, lat: 40.2, lon: 17.4, name: Capital City, ref: my.capital}
  - {id: 2, lat: 40.23, lon: 17.48, name: Seaside, ref: my.seaside}
  - {id: 3, lat: 40.27, lon: 17.52, name: Highlands, ref: my.highlands}
  - {id: 4, lat: 49.85, lon: 17.6, name: Lake District Town, ref: my.lakes}
  ```

- Create your config file (call it pf_config.yml), with the following fields:
  ```
  # where you want your point forecasts to be stored
  store_dir = 'path/to/your/data' 

  # Generate forecasts for all points whose `ref` startins with `vi.is.` 
  poi = 'vi.is.%'

  # path to the file describing station created metadata you
  poi_metadata = 'locations.yml'  
  ```
  
- You can now activate your virtual environment and call point forecast script with these commands:
  ```
  . activate weather_hills
  python [path_to_WeatherHills]/PointForecast/point_forecast.py 
    --config pf_config.yml
    --components wind_dir,wind_speed,temp
    --analysis [analysis date in IOS format: 2015-07-28T00:00:00]
    --wrfout [path to your wrfout]
  ```
  
## Setting up routine point forecast generation within a trigger rule

- Ensuring the directory structure Create a directory that you will use to run the point forecast script. Create symbolic link called 'input' to the directory where the results of your jobs are stored. Create a directory called 'output' where you will collect your point forecasts. Put your pf_config.yml and poi.yml files in this directory. It is worth to add/edit the following entries to your config file content:

  ```
  # To create a folder for each analysis and within it a file fore each point
  output_template: '{analysis_date:%Y-%m-%dT%H:%M:%S}/pf-{ref}.csv'

  # To skip the first 3 timesteps of your forecast
  spinup: 3
  ```
    
- Adding a trigger rule for point forecast generation: analogously to other rules in your trigger setup file. It is handy and keeps your trigger config clean to create a shell script running the command and call this script within the trigger rule.
  ```
  # you can change this name to something more meaningful
  point-forecast:

    # The name of the rabbitmq exchange  
    exchange: 'jobs.oper'
    
    # Which keys to generate forecasts on
    key: 'job.island-3.*.model-done'
    
    # Directory to run the script in
    dir: '${TJ_DIR}/point-forecast_vi.is'
    
    # The command to run
    cmd: './pf.sh {analysis} input/{dir}/model/{wrfout_d02}'
    
    # If the script hasn't run for this many hours, emit an error message
    timeout: 10
  ```
  
- Put the following script in the directory you created in 1, ensuring you replace the paths,
config file name and components with what suits you.

  The sample script:
  ```
  #!/usr/bin/env bash
  analysis=$1
  wrfout=$2
  HOME=/home/oper
  WH_PY=$HOME/miniconda/envs/weather_hills/bin/python
  WH_DIR=$HOME/code/WeatherHills.git
  ${WH_PY} ${WH_DIR}/PointForecast/point_forecast.py \
    --config pf.yml \
    --components temp wind_speed wind_dir prec_rate total_clouds mslp\
    --analysis ${analysis} \
    --wrfout ${wrfout}
  ```
 