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

Il monitor è un semplice "osservatore" che si limita a scaricare i risultati man mano che li trova e lanciare per ognuno i processi UPP su Galileo.
Per far ripartire WPS e run su Galileo, è necessario collegarsi a Dumbo e lanciare come root questo processo:

```bash
sudo /root/wps19.sh
```

fare attenzione perchè questo script rilancia, alla fine del WPS per la OL, anche la run ITA. Commentare il comando alla fine dello script nel caso lo si debba lanciare a mano.



Per visualizzare il log del monitor:

```
sudo journalctl -u wrfm -n 2000 -f
```

# Processi di postprocessing UPP.

Per rilanciare i processi di postprocessing su Galileo 100, dalle ore START ad END, si può usare sulla 213
questo comando:

```bash
wget -O - http://localhost:8082/api/upp/YYYYMMDDHH/a/START/END
```

per la OL, il comando precedente funziona solo se la run è ancora in corso, altrimenti
è necessario fare prima:
 
```bash
wget -O - http://localhost:8082/api/start-today
```

per riavviare la run odierna del monitor ma in una modalità "spenta", che esegue solo gli upp 
quando attivati manualmente con chiamate a /api/upp


