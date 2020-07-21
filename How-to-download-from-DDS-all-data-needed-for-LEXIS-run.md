# GFS data

Various components of the simulations requires GFS data as input.
GFS are organized in datasets, with every dataset containing 
384 hours of forecast, 1 hour of initial conditions and 1 file 
of analysis (available at 00, 06, 12 and 18UTC a given day).

Also, the nooa service to download the data is able to filter 
a subregion of interested, thus greatly reducing size of 
downloaded data.

Each file can be downloaded using following URLs:

```curl
https://nomads.ncep.noaa.gov/cgi-bin/filter_gfs_0p25.pl?file=gfs.t${ds_hour}z.pgrb2.0p25.${fileno}&all_lev=on&all_var=on&subregion=&leftlon=${leftlon}&rightlon=${rightlon}&toplat=${toplat}&bottomlat=${bottomlat}&dir=%2Fgfs.${ds_date}%2F${ds_hour}
```

where the various variable represents: 

- **ds_date**: the date of start of the dataset (format YYYYMMDD)
- **ds_hour**: the hour of start of the dataset (format HH, eg. 00, 06, 12, 18)
- **leftlon,rightlon,toplat,bottomlat**: boundaries of requested subregion
- **fileno**: file of the dataset to download, set to:
     _anl_ for analysis file
     _f000_ for initial conditions
     _f000_-_f384_ for forecasted hours
 

# WPS

WPS need the following external data to run:

* Static geographic data - https://www2.mmm.ucar.edu/wrf/users/download/get_sources_wps_geog.html
* GFS model data - used for italian case studies
* IFS model data - used for french case studies

For usage with WRF, we need N hours of GFS or IFS data, starting from the beginning of the run,
where N is the number of forecast hours we want to produce.

For WRF with data assimilation, we need in addition the data for hour N-3 and N-6. 
E.g. to forecast from 2020-06-10 00:00 upto 2020-06-11 00:00, we'll need:

* 2020-06-09 18:00
* 2020-06-09 21:00
* from 2020-06-10 00:00 upto 2020-06-11 00:00

in practice for the free run starting  from 2020-06-10 00:00 up to 2020-06-11 00:00, we will have to download GFS data with 

• ds_date: the date of start of the dataset (format YYYYMMDD) = 20200608
• ds_hour: the hour of start of the dataset (format HH)   = 18
# DDS Authentication 

DDS use Key Kloak for authentication. You need to obtain a token in order to authenticate any following requests.
To get a token, issue a POST request to `https://testauth.cimafoundation.org/auth/realms/webdrops/protocol/openid-connect/token`
the request body must be formatted as `application/x-www-form-urlencoded` and must include the relative Content-Type header.

The body must include following fields:

* grant_type=password
* username=[provided to you by CIMA]
* password=[provided to you by CIMA]
* client_id=webdrops


On success, you'll receive a JSON formatted response, containing an "access_token" field you can use to authenticate subsequent requests, using a Bearer Token authorization header.

# WRFDA

WRFDA can assimilate data of wunderground stations. These can be downloaded issuing various requests as explained below.
All this requests need to be authenticate using a Bearer Token authorization header obtained as explained above.
Service temporary base URL is `http://172.16.104.16:8020/app/`. It will be changed once the service will be publicly available.

## Retrieve wunderground station data:

WRFDA can assimilate the following variables from wunderground stations:

* IGROMETRO -> relative humidity
* TERMOMETRO -> air temperature
* PLUVIOMETRO -> precipitation
* ANEMOMETRO -> wind speed
* BAROMETRO -> pressure
* DIREZIONEVENTO -> wind direction

```<Dewetra sensor class> -> <variable name>```

For each one of these sensor classes, we will provide by some meaning, a file that contains the ids of all stations to download for each one of the case study dates. We pre-filtered the data of these stations to exclude the ones that are not performing well for the date of the study. 

Alternatively if you have to assimilate a different date, you can download a list of all available stations by issuing an authenticated GET request on URL `/sensors/list/<SENSOR NAME>`. You will receive a JSON file in the following format:

```json
{
    "id": "-1937152789_2",
    "name": "Giardino Botanico Celle",
    "lat": 44.343433,
    "lng": 8.54158,
    "mu": "mm"
  },
  {
    "id": "-1937157087_2",
    "name": "Località Beo",
    "lat": 44.05301,
    "lng": 8.088548,
    "mu": "mm"
  },
  {
    "id": "-1937156901_2",
    "name": "Suvero",
    "lat": 44.265083,
    "lng": 9.776026,
    "mu": "mm"
  },

...

]
```

You must save each station "id" field for later.

* To dowload data for a single id, you have to issue an authenticated GET to this URL:
`sensors/data/<SENSOR CLASS>/<SENSOR ID>/?from=<START DATE>&to=<END DATE>`

_dates must be in YYYYMMDDhhmm format, and in UTC timezone_

* To bulk download data for multiple sensors in a single call, issue a POST request to URL `sensors/data/<SENSOR CLASS>` with this JSON body:

```
{
    "sensorClass": "<SENSOR CLASS>",
    "from": "<START DATE>",
    "to": "<END DATE>",
    "ids": [<LIST OF SENSORS ID>]
}
```

_dates must be in YYYYMMDDhhmm format, and in UTC timezone_

> In a run that start at moment N, WRFDA need to assimilate 3 instant in time: N, N-3H, N-6H.
These 3 moments can be downloaded with 3 sets of http requests for the 3 specific moment, or otherwise
with a unique http call that download all data from N-6H to N.

## Retrieve radar data

Our WRFDA run also assimilates radar data, with the same timing as the personal weather stations (N, N-3H, N-6H).
For each one of these needed instants, three sets of data are needed for the different levels. These dataset have ids CAPPI2, CAPPI3, CAPPI5.

You can download the datasets issuing GET authenticated requests to the following URL:

`coverages/data/RADAR_DPC_HDF5_CAPPI/<DATETIME>/<DATASETID>/-/all`

For each requests, on success you'll receive a netcdf file containing the requested radar data.

## Continuum

Continuum needs wunderground station data from 60H before the start of the run. The datasets can be downloaded as explained for the WRFDA part.

However, the needed sensors are differents:

* IGROMETRO    -> relative humidity
* TERMOMETRO -> air temperature
* PLUVIOMETRO -> precipitation
* ANEMOMETRO -> wind speed
* RADIOMETRO -> incoming radiation

## Risico

Risico could make use of the following sensors data:

* TERMOMETRO -> air temperature
* PLUVIOMETRO -> precipitation
* IGROMETRO    -> relative humidity

Risico needs station data for 72H before the start of the run.