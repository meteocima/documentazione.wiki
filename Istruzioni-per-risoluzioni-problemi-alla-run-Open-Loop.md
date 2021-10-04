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


# Verificare consegna della OL sulla 19:

Per verificare che i file siano stati consegnato sulla 19, verificare che i file siano presenti nelle seguenti directory:

__Dominio 3:__

```
sudo ssh -i /home/wrfprod/.ssh/id_rsa.wrfprod wrfprod@130.251.104.19 ls /share/archivio/experience/data/MeteoModels/WRF_ARPAL/2020/05/30/0000 
```

__Dominio 1:__

```
sudo ssh -i /home/wrfprod/.ssh/id_rsa.wrfprod wrfprod@130.251.104.19 ls /share/archivio/experience/WRF_WORLD/Native
```

# Il monitor sulla 213

Sulla 213, si puo' usare questo comando per riavviare il monitor Go della OL:

```
sudo systemctl restart wrfm
```

Il monitor rimane di default inattivo. 
Per attivare il monitoraggio della run odierna, usare questo comando:

```
wget -O - http://localhost:8082/api/monitor-today
```

Per visualizzare il log del monitor:

```
sudo journalctl -u wrfm -n 2000 -f
```



