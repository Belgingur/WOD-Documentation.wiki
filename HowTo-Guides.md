# Database HowTo Guides

## HowTo connect to the Troupe Database

Many of the guidelets below require you to connect to the database. The simplest way to do that is to be a `sudo` user on the database server and run:
```bash
sudo -u postgres psql troupe
```

Alternatively, find the password for the `troupe` database user with `grep troupe.db.password ~saltmaster/wod.git/deploy/pillar/deployments/$(hostname -s)-secrets.sls` and then run

```bash
psql -h localhost -U troupe
```

You may want to consult the [introduction to psql](http://postgresguide.com/utilities/psql.html) to use this effectively.

## HowTo submit a forecast job

To create a new forecast job in the WOD system it is simplest to log onto
`https://wod.DOMAIN.TLD/api/v1/jobs` (adjusting hostname as needed). If no users have been created, find the password for the `admin` API user with `grep admin.api.password ~saltmaster/wod.git/deploy/pillar/deployments/$(hostname -s)-secrets.sls` and use that.
 
Now fill in the form next to the `Submit Job` button: 
- `ref` leave empty as the system will automatically fill it in.
- `title` put a short human-readable title for the new job.
- `cen_lat`, `cen_lon` specify the center of the forecast area
- `start` leave empty to start from the current time. Otherwise, give a date in [ISO 8601 format](https://en.wikipedia.org/wiki/ISO_8601): `YYYY-MM-DDThh:mm:ss`
- `length` for testing purposes and creating prototypes for schedules, stick to short duration of six hours or so.
- `type` Finally, choose the type of job to run. For a full list of available types run `ls -1 /wodroot/troupe/src/data_model/job_types /wodroot/job_types`.

## HowTo schedule a routine forecast

Routine forecasts are represented as Schedule records referencing a particular prototype Job. If you just submitted the prototype Job, you will already be at the Jobs detail page. Otherwise find the prototype Job on `https://wod.DOMAIN.TLD/wod/api/1.0/jobs` and click the link on it's `uri` value.

Fill in the Schedule form:
- `period_length` is the duration of the forecasts in hours
- `period_offset` is how many hours after the analysis date to output useful data
- `ref` a meaningful name for the schedule, consisting of alphanumeric characters, `-` and `_`. Examples are `isl-9`, `cpv-5-1` and `africa-9` for descriptive names.

Now press the Schdule button.

## HowTo cancel a routine forecast

[Connect to the `troupe` database](#howto-connect-to-the-troupe-database) and list the active schedules.

```sql
SELECT * FROM schedule WHERE expires > now();
```

Note the `ref` of the schedule that you want to modify. Replace `XXX` below with the actual `ref` value

```sql
BEGIN;
UPDATE schedule
SET expires=lt_analysis
WHERE ref='XXX';
```

Not list the active schedules again and if it looks correct, issue `COMMIT;`

## HowTo see the latest `plot_sets` in a schedule

[Connect to the `troupe` database](#howto-connect-to-the-troupe-database) and list the active schedules.

```sql
SELECT * FROM schedule WHERE expires > now();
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

## HowTo delete or change `plot_sets` in WOD

[Connect to the `troupe` database](#howto-connect-to-the-troupe-database), list the latest `plot_sets` for the schedule as above and note the `id` of the `plot_set` you want to modify. Replace the `NNN` below with that value.

Once you have made any changes that you want, list the `plot_sets` again to verify that the list looks correct and then `COMMIT;`

**To Delete `plot_sets`:**
```sql
BEGIN;
DELETE FROM plot_set WHERE id=NNN;
```

**To Change `plot_sets`:**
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

The changes should now become visible on the web site (although you may need to clear the web server cache and the web client cache!) and once it looks correct, update the `schedule` to make the modified job the new prototype:

```sql
UPDATE schedule
SET prototype_id=lt_job_id
WHERE ref='XXX';
```

## HowTo change length of scheduled jobs

[Connect to the `troupe` database](#howto-connect-to-the-troupe-database) and list the active schedules:

```sql
SELECT * FROM schedule WHERE expires > now();
```

Note the `ref` of the schedule you want to update. Replace the `XXX` below with that value. To change the the forecast so domain 1 goes for 7 days and domain 2 and all subsequent domains go for 72 hours, do:

```sql
BEGIN;
UPDATE schedule
SET period_length='{7 days, 72 hours}'
WHERE ref='XXX';

SELECT * 
FROM schedule 
WHERE ref='XXX';
```

If the changes look correct, run `COMMIT;`


## HowTo change when scheduled jobs are run

```sql
UPDATE schedule 
SET recurrence='*:00,12'
WHERE ref='XXX';
```

## Some handy sql commands

List active schedules, with some details about the last triggered job

```sql
SELECT s.ref, s.lt_analysis, s.recurrence, s.pri_base, 
       j.submitted-j.analysis AS submitted_after,
       t.started-j.submitted AS model_wait, 
       t.ended-t.started AS model_time
FROM schedule s 
JOIN job j ON j.id=s.lc_job_id 
JOIN task t ON t.job_id=j.id AND t.type=4
WHERE expires > now()
ORDER BY model_time DESC;
```

**Columns:**
- `submitted_after` is the time between analysis time and job submission.
- `model_wait` is how much time passed from when the job was submitted until a modeller started running the forecast.
- `model_time` how long it took to run the forecast

## HowTo work with clients in the database


**List current clients:**
```sql
SELECT * FROM client;
```

**Delete a client/user:**

To delete the user with username `XXX` do:

```sql
BEGIN;

DELETE 
FROM client
WHERE ref='XXX';

SELECT *
FROM client;
```

If everything looks OK, execute `COMMIT`.

**Change the password of a client/user:**

To change the password of user `XXX` to `NEW-PASSWPRD`
```sql
BEGIN;

UPDATE client
SET key=md5('wodsalt'||ref||'NEW-PASSWORD')
WHERE ref='XXX';

SELECT *
FROM client;
```

If everything looks OK and the `key` value has changed, issue a `COMMIT;`.


# Web Server HowTo Guides

## HowTo clean the web-server cache

Run `/wodroot/bin/nginx_clear_cache`

# Job Types HowTo Guides

## HowTo apply changes to `job_types`

When `job_types` have been created or renamed, it is necessary to restart the WOD service Conductor and APIs with
```bash
sudo systemctl restart wod_troupe_conductor wod_troupe_api_v2
```
To avoid a job of the new type failing initially and having to be automaticaly retried, you need to restart the WOD modeller on all modeller machines. Note however that this may interrupt running model runs which will then have to be automatically restarted. Do this with:

```bash
sudo salt '*' cmd.run 'systemctl restart wod_troupe_modeller-*'
```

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

To create a new forecast type it is simplest to copy an existing `job_type`
directory and modify it to fit ones specific needs. Finally, [restart troupe processes](howto-apply-changes-to-job_types).

## HowTo change `job_type` name in WOD

To change the name of a `job_type`, do::
```bash
cd /wodroot/job_types
mv OLDNAME NEWNAME
```

Then [connect to the `troupe` database](#howto-connect-to-the-troupe-database) and:

```sql
SELECT count(*)
FROM job
WHERE type='OLDNAME' ;

BEGIN;
UPDATE job set type='NEWNAME' where type='OLDNAME' ;
```

Finally, restart processes as described above.

# Plotting HowTo Guides


It is possible to use the plot part of the WOD environment in command line mode. The following example works for `wod_dev@sindri.belgingur.is`:
```bash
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

- Preparing your environment
If you haven't used anything from the WeatherHills system before, you have to make
sure it is properly set up. All you need is a virtual environment called weather_hills, that
should be available in a path similar to ~/anaconda/envs/weather_hills.

- Create your file with metadata about places you want your forecasts for. Make "ref"
values contain a common prefix indicating your country/organization. Save it as
locations.yml. The format of the file should be according to the example:
  ```yaml
  - {id: 1, lat: 40.2, lon: 17.4, name: Capital City, ref: my.capital}
  - {id: 2, lat: 40.23, lon: 17.48, name: Seaside, ref: my.seaside}
  - {id: 3, lat: 40.27, lon: 17.52, name: Highlands, ref: my.highlands}
  - {id: 4, lat: 49.85, lon: 17.6, name: Lake District Town, ref: my.lakes}
  ```

- Create your config file (call it pf_config.yml), with the following fields:
  ```yaml
  # where you want your point forecasts to be stored
  store_dir: 'path/to/your/data' 

  # Generate forecasts for all points whose `ref` startins with `vi.is.` 
  poi: 'vi.is.%'

  # path to the file describing station created metadata you
  poi_metadata: 'locations.yml'  
  ```
  
- You can now activate your virtual environment and call point forecast script with these commands:
  ```bash
  . activate weather_hills
  python [path_to_WeatherHills]/PointForecast/point_forecast.py 
    --config pf_config.yml
    --components wind_dir,wind_speed,temp
    --analysis [analysis date in IOS format: 2015-07-28T00:00:00]
    --wrfout [path to your wrfout]
  ```
  
## Setting up routine point forecast generation within a trigger rule

- Ensuring the directory structure Create a directory that you will use to run the point forecast script. Create symbolic link called 'input' to the directory where the results of your jobs are stored. Create a directory called 'output' where you will collect your point forecasts. Put your pf_config.yml and poi.yml files in this directory. It is worth to add/edit the following entries to your config file content:

  ```yaml
  # To create a folder for each analysis and within it a file fore each point
  output_template: '{analysis_date:%Y-%m-%dT%H:%M:%S}/pf-{ref}.csv'

  # To skip the first 3 timesteps of your forecast
  spinup: 3
  ```
    
- Adding a trigger rule for point forecast generation: analogously to other rules in your trigger setup file. It is handy and keeps your trigger config clean to create a shell script running the command and call this script within the trigger rule.
  ```yaml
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
  ```bash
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
 