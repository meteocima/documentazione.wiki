# eseguire una OL con data custom

Per eseguire una OL con data custom, si puó
usare lo script /root/wps-g100.sh su dumbo

Lo script accetta 3 parametri, che se assenti vengono
impostati di default.

Allo stato attuale si puó lanciare quindi una run con
il seguente comando:

```
/root/wps-g100.sh 'Thu 01 Apr 2024 00:00:00 UTC' '00' ' + 2 days' 
```

Il primo parametro indica la data di partenza della
run, il terzo la durata (in questo esempio 48 ore) ed il secondo
l'ora di partenza
I parametri 1 e 3 vanno inseriti sempre in inglese.

La procedura funziona solo nel lasso di tempo della
reservation, se si vuole lanciarla al di fuori bisogna commentare a mano
il template nella riga dove inserisce la reservation.

La procedura cancella la directory sul server AWS, se
si vuole disabilitarlo bisognerá commentare la riga:


```
# clear repository directory on AWS server
ssh -i /root/.ssh/id_rsa.wrfprod
wrfrepo@africa.cimafoundation.org rm
repository/'*'
```

Il postprocessing parte comunque per la data odierna,
se serve fare il postprocessing bisognerá modificare il monitor, ci
vorrá una mezza giornata di tempo.

Se non serve fare il postprocessing, é sufficiente
commentare questa riga:

```
# START WRF OL MONITOR ON 213
wget http://130.251.104.213:8082/api/monitor-today
```

## esecuzione comando di Agostino

in $WORK/scripts troverai due script python_post_processing_arg.py e slurm_ppp_arg.sh
Devi copiarli dentro la directory ol ed usare questi.
per lanciare slurm_ppp_arg.sh devi usare

```
sbatch slurm_ppp_arg.sh
```

prima peró devi impostare la variabile DATE
che trovi dentro slurm_ppp_arg.sh.

Lo script attuale sovrascriverebbe i file dell'operativo
che abbiamo archiviato su drihm per la stessa data. Non sembrandomi
desiderabile, ho commentato le ultime due righe in slurm_ppp_arg.sh

Se dovessi invece effettivamente sovrascriverli, puoi
decommentarle, altrimenti dovrai spostarti il file con i risultati a mano.

Ho giá lanciato la data che hai fatto oggi per provare:
troverai il file risultante all_ztd_20230114

