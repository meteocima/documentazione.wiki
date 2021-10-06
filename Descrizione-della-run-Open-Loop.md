# Ambiente e directories

Questo è uno schema di come funziona la run Open Loop:

![WRF OL.jpg](https://github.com/meteocima/documentazione/blob/master/WRF%20OL.jpg)


La run open loop gira su Dumbo per la parte WPS, 
e su Galileo 100 per la parte WRF.

Gli script sono posizionati in un percorso fisso sul server Galileo100: `$WORK/scripts`.

E' possibile scaricarli direttamente da github se dovessero essere ripristinati:

```bash
cd $WORK
git clone https://github.com/meteocima/ol-2021
```

Inoltre, in `$WORK` devono essere presenti le seguenti directories:

* prg - contiene i vari binari utilizzati dalla catena
* prg/WRF-3.9.1.1 - WRF con registry modificato, compilato con compilatori Intel. 
    I sorgenti possono essere recuperati da https://github.com/meteocima/WRF/tree/v3.9.1.1-cima
    se fosse necessario ricompilare WRF con le stesse modifiche.
* prg/deps - le dependency utilizzate da WRF-3.9.1.1 e UPP
* prg/UPP-v2.2 - binari di UPP

Queste directories contengono invece la run vera e propria e vengono create a run-time dagli script
ogni mattina:

* $WORK/ol - contiene la work directory di WRF
* $WORK/ol/UPPV2.2 - work directory di UPP per tutte le ore da elaborare

## Elenco degli script

* __slurm_plotmap.template__ 
template dello script sbash per eseguire il postprocessing python. Lo script `setReservation.sh` lo copia in $WORK/ol/slurm_ppp.sh con la reservation corretta.
* __scriptWrf.template__ 
template dello script sbash per eseguire WRF. Lo script `setReservation.sh` lo copia in $WORK/ol con la reservation corretta.
* __run_upp.template__ 
template dello script sbash per eseguire WRF. Lo script `setReservation.sh` lo copia in $WORK/ol/UPPV2.2/run_upp con la reservation corretta.
* __clean.sh__
preparare una nuova work dir in $WORK/ol. Se una directory
$WORK/ol e' gia' esistente, viene rinominata in $WORK/ol.bak.Eventuali directory $WORK/ol.bak pre-esistenti sono cancellate.
* __python_post_processing.py__
Script python per eseguire il post processing. 
Viene eseguito in `slurm_plotmap.template`
* __setReservation.sh__
Copia tutti i templates $WORK/ol/slurm_ppp.sh con la reservation corretta.
Dopodiche' esegue $WORK/ol/scriptWrf per avviare la 
run WRF. 
* __script_upp.sh__
Crea uno script upp per eseguire il postprocessing di un'ora specifica. Lo script viene creato in $WORK/ol/UPPV2.2/run_upp<NN>.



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

# Ricreare l'ambiente UPP da capo su G100

Per ricreare da capo la directory UPP,
fare il login su Galileo100, e quindi eseguire
i comandi qui sotto.
In caso sia necessario, riavviare anche il monitor sulla 213 come spiegato sopra.


```bash
# move to ol workdir
cd $WORK/ol

# remove and recreate UPP workdir
rm -rf UPPV2.2/
mkdir UPPV2.2/

# copy UPP template, and set current
# day reservation name
cp ../scripts/run_upp.template UPPV2.2/run_upp
export LC_TIME="en_US.UTF-8"
export DT_NOW=${1:-`date -u`}
export DAY_NOW=${DT_NOW:0:3}
sed -i 's@$reservationDate@'"$DAY_NOW"'@g' UPPV2.2/run_upp

# copy UPP script
ln -fs $WORK/scripts/script_upp.sh .
```