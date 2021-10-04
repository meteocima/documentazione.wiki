La run open loop gira su Dumbo per la parte WPS, 
e su Galileo 100 per la parte WRF.


# Problemi nella delivery finale a Dewetra

1) collegarsi a drihm
2) I comandi vanno eseguiti come utente `antonio`:

```
sudo su antonio
```

3) rilanciare a mano lo script di delivery finale su Dewetra:

```
send_to_dds.sh /share/wrf_liguria/regrid_wrf/rg_wrf-30052020_00UTC/ 202005300000
```