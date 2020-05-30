# Come rilanciare gli script di delivery di DA e OL

1) collegarsi a drihm
2) I comandi vanno eseguiti come utente `antonio`:

```
sudo su antonio
```

> Questo comando è sempre inquietante 😄

3) Per riconsegnare la OL:

```
send_to_dds.sh /share/wrf_liguria/regrid_wrf/rg_wrf-30052020_00UTC/ 202005300000
```
4) Per riconsegnare la DA:

```
send_to_dds_test.sh /share/wrf_liguria/regrid_wrf/rg_wrfda-30052020_00UTC/ 202005300000
```

> Le date e ore vanno naturalmente sostituite con quelle della run da consegnare. Fare attenzione che la prima è in formato DDMMYYYY_HH e la seconda YYYYMMDDHHmm (coi minuti sempre a 0)


5) Per verificare che il file sia stato consegnato sulla 19:

x la OL:
```
sudo ssh -i /home/wrfprod/.ssh/id_rsa.wrfprod wrfprod@130.251.104.19 ls /share/archivio/experience/data/MeteoModels/WRF_ARPAL/2020/05/30/0000
```

x la DA:
```
sudo ssh -i /home/wrfprod/.ssh/id_rsa.wrfprod wrfprod@130.251.104.19 ls /share/archivio/experience/data/MeteoModels/WRF_TEST/2020/05/30/0000
```



