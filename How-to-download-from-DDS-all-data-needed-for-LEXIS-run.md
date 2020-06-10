## WPS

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

## DDS

To get a token, issue a POST request to `https://testauth.cimafoundation.org/auth/realms/webdrops/protocol/openid-connect/token`
the request body must be formatted as `application/x-www-form-urlencoded` and must include the relative Content-Type header.

The body must include following fields:

* grant_type=password
* username=<provided to you by CIMA>
* password=<provided to you by CIMA>
* client_id=webdrops_api
* client_secret=<provided to you by CIMA>



## Risico

## Continuum

## WRFDA
