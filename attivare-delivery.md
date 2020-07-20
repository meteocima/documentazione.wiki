# Come rilanciare gli script di delivery Dewetra di DA e OL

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


# Come consegnare a mano un file WRFOUT mancante

Attualmente i file wrfout uppdati sono su dumbo, nei percorsi
/home/UPPV2.2/postprd00_<HOUR> oppure /home/UPPV2.2/postprd12_<HOUR>
per le run di mattina e sera. I file sono nominati WRFPRS_d03.<HOUR>,
vanno rinominati in wrfcima_YYYYMMDDHH-HOUR.grb2 prima di copiarli a
mano. Oppure, si può usare http://localhost:8091/api/upp per rilanciare il processo UPP dal
monitor, in questo caso il file OUT ed anche il file AUX vengono
riconsegnati a tutti i destinatari.

# Come riavviare i monitor

Sì puo' usare il comando `sudo systemctl restart wrfda` per la DA, `sudo systemctl restart wrfm`
per la OL e `sudo systemctl restart wrfita` per la ITA