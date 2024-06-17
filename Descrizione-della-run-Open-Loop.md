

# Open loop

Questo è uno schema di come funziona la run Open Loop:

> __!ATTENZIONE! Questo schema dá un'idea del funzionamento generale del sistema, ma non é aggiornato. Fare riferimento alle istruzioni nella pagina per capire il funzionamento corrente della run__

![WRF OL.jpg](https://github.com/meteocima/documentazione/blob/master/WRF%20OL.jpg)


## Repositories

La run é divisa in questi due repositories. Gran parte di questa documentazione é una copia delle istruzioni nei rispettivi readme: 

1) https://github.com/meteocima/ol-2021 - script bash e python per l'esecuzione della run su Dumbo e Galileo
2) https://github.com/meteocima/wrfol - script Go per il monitor della run


## Descrizione e comandi utili

La run open loop gira su Dumbo per la parte WPS, 
e su Galileo 100 per la parte WRF.


### Problemi nella delivery finale a Dewetra

1) collegarsi a drihm
2) I comandi vanno eseguiti come utente `antonio`:

```
sudo su antonio
```

3) rilanciare a mano lo script di delivery finale su Dewetra:

```
send_to_dds.sh /share/wrf_liguria/regrid_wrf/rg_wrf-30052020_00UTC/ 202005300000
```


### Verificare consegna della OL sulla 19:

Per verificare che i file siano stati consegnato sulla 19, verificare che i file siano presenti nelle seguenti directory:

__Dominio 3:__

```
sudo ssh -i /home/wrfprod/.ssh/id_rsa.wrfprod wrfprod@130.251.104.19 ls /share/archivio/experience/data/MeteoModels/WRF_ARPAL/2020/05/30/0000 
```

__Dominio 1:__

```
sudo ssh -i /home/wrfprod/.ssh/id_rsa.wrfprod wrfprod@130.251.104.19 ls /share/archivio/experience/WRF_WORLD/Native
```

### Il monitor sulla 213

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
sudo /root/wps-g100.sh
```

Per visualizzare il log del monitor:

```
sudo journalctl -u wrfm -n 2000 -f
```

### Processi di postprocessing UPP.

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


## Ambiente e directories

### Galileo

Gli script presuppongono di essere posizionati in un percorso
fisso sul server Galileo100: `$WORK/scripts`.

E' possibile scaricarli direttamente da github se dovessero essere ripristinati:

```bash
cd $WORK/repos
git clone https://github.com/meteocima/ol-2021
```

Gli scripts devono essere linkati con nome `scripts` sotto `$WORK`:
```bash
cd $WORK/
ln -s $WORK/repos/ol-2021 scripts
```

Inoltre, in `$WORK` devono essere presenti le seguenti directories:

* prg - contiene i vari binari utilizzati dalla catena
* prg/WRF-3.9.1.1 - WRF con registry modificato, compilato con compilatori Intel. 
    I sorgenti possono essere recuperati da https://github.com/meteocima/WRF/tree/v3.9.1.1-cima
    se fosse necessario ricompilare WRF con le stesse modifiche.
* prg/deps - le dependency utilizzate da WRF-3.9.1.1 e UPP
* prg/UPPV4.1 - binari di UPP

Queste directories contengono invece la run
vera e propria. Devono peró essere create manualmente, in quanto a run-time gli script
si aspettano che esse esistano giá, e gli script, prima dell'esecuzione di ogni run,
si limitano a cancellare tutti i files presenti dentro le directories. Questo comportamento 
si é reso necessario per risolvere un problema temporaneo al file-system di G100 che non consentiva all'utente
di creare nuove directories.

* $WORK/ol - contiene la work directory di WRF
* $WORK/ol/wptools - contiene le dependencies dello script python `python_post_processing.py`
* $WORK/ol/UPPV2.2 - work directory di UPP
* $WORK/ol/UPPV2.2/postprd{00..48} - work directory di UPP per tutte le ore da elaborare

### Dumbo

* Lo script `wps-g100.sh` deve essere copiato in /root/wps-g100.sh. Da questo percorso
viene eseguito dal cron dell'utente `root`. Vedere [Come modificare la crontab](#come-modificare-la-crontab) per modificare cambiare orario di esecuzione o disabilitare.
* In /root/WPS e /root/WRFV3 devono essere presenti le versioni di WRF e WPS utilizzate per il preprocessing.
* La working directory del sistema di preprocessing su DUMBO é `/var/local/wps`
* La directory /root/WPS contiene, oltre i binaries di WPS, anche i templates delle namelists usate dai processi. Questi file
  sono `namelist.input` e `namelist.wps`. Lo script `wps-g100.sh` imposta le date corrette in queste namelist, le utilizza per eseguire
  WPS, e quindi egsegue l'upload di `namelist.input` su G100 per la successiva esecuzione di WRF.

### Come modificare la crontab.

Lo script `wps-g100.sh` viene eseguito tramite il cron dell'utente `root`. 

Se fosse necessario disabilitarne la partenza o modificare l'orario, eseguire su Dumbo il seguente comando per modificare la crontab:

```bash
sudo crontab -e
```

Questo comando aprirá `vi` e vi consentirá di disabilitare il comando (commentando tutta la linea con un carattere #) oppure di modificare l;orario di partenza.
La crontab sará modificata automaticamente alla chiusura di `vi`.

## Elenco dei files

### Su Galileo

* __slurm_plotmap.template__ 
template dello script sbash per eseguire il postprocessing python. Lo script `setReservation.sh` lo copia in $WORK/ol/slurm_ppp.sh con la reservation corretta.
* __scriptWrf.template__ 
template dello script sbash per eseguire WRF. Lo script `setReservation.sh` lo copia in $WORK/ol con la reservation corretta.
* __run_upp.template__ 
template dello script sbash per eseguire WRF. Lo script `setReservation.sh` lo copia in $WORK/ol/UPPV2.2/run_upp con la reservation corretta.
* __clean.sh__
preparare la work directory in $WORK/ol per una nuova run, cancellando tutti i files presenti nella directory, ma mantenendo tutte le sottodirectories (vedi la nota sopra). Vengono anche ricreati tutti i link necessari all'interno della work directory.

* __python_post_processing.py__
Script python per eseguire il post processing. 
Viene eseguito in `slurm_plotmap.template`
* __setReservation.sh__
Copia tutti i templates con la reservation corretta. Dopodiche' esegue in `$WORK/ol` `sbatch scriptWrf` per avviare la 
run WRF. 
* __script_upp.sh__
Crea uno script upp per eseguire il postprocessing di un'ora specifica. Lo script viene creato in $WORK/ol/UPPV2.2/run_upp<NN>.

### Chiavi SSH necessarie su Galileo 100

Per poter caricare su drihm i risultati del postprocessing python, questa chiave SSH deve essere presente su Galileo, per potersi collegare via SSH a drihm come utente `antonio`: `/g100/home/usera07cim/a07cim00/.ssh/id_rsa.parodiproject`.
Se fosse necessario recuperare la chiave, essa é presente su drihm, in questo path: `/root/.ssh/id_rsa.parodiproject`


### Su Dumbo

* __wps-g100.sh__ 
Script che esegue su Dumbo i processi WPS di pre-processing. Deve essere copiato in `/root`. Da qui viene eseguito dal cron dell'utente `root`. Vedere [Come modificare la crontab](#come-modificare-la-crontab) per modificare cambiare orario di esecuzione o disabilitare.
Questo script richiama, via SSH, lo script `clean` su Galileo100 per preparare la work dir in $WORK/ol.
Finito il preprocessing, questo script avvia il monitor `WRFM` su `drihm` e via SSH esegue `setReservation.sh` su Galileo per avviare la run principale WRF.

* __namelist.input__, __namelist.wps__
Templates delle namelist, da copiare in `/root/WPS`. Da qui lo script li copia, imposta le date corrette e li utilizza
per la run corrente.


## Monitor Golang 

Questo repository contiene i sorgenti del sistema di monitoraggio della run open loop.
C'é un secondo repository associato che contiene tutti gli script bash e python necessari per l'esecuzione della 
run open-loop. Questi script vanno installati, come spiegato nell'altro repository, sulle macchine dumbo e galileo 100.
Questo repository associato é https://github.com/meteocima/ol-2021

## Come compilare il sistema

1) Se non ancora installato, seguire le istruzioni qui per installarsi l'ambiente di lavoro Go:
[Installare-ambiente-di-lavoro-go](https://github.com/meteocima/documentazione/wiki/Installare-ambiente-di-lavoro-go)

2) Clonare questo repository (verificare prima che il proprio utente github sia [membro del gruppo meteocima](https://github.com/orgs/meteocima/people))

```
git clone https://github.com/meteocima/wrfol.git
cd wrfol
```

3) Impostare l'utilizzo di repository privati

```
export GOPRIVATE=github.com/meteocima
```

4) Salvare le proprie credenziali di accesso a github con

```
git config credential.helper store
```

5) Compilare l'eseguibile con questo comando:

```
go build -o wrfm .
```

## Installare il sistema su drihm

Il sistema é installato sulla macchina drihm come servizio systemd.
Il file di configurazione é presente su drihm in `/etc/systemd/system/wrfm.service`
Se fosse necessario recuperarlo, il file é salvato [qui](https://github.com/meteocima/ol-2021/blob/master/wrfm.service)

Il file eseguibile deve essere copiato in `/usr/local/bin/wrfm` e deve essere eseguito come utente `root`.
Allo stato attuale non é possibile eseguire il processo come utente normale (wrfprod per gli altri servizi della macchina)
perché il processo deve accedere alle home directory di diversi utenti.

La work directory del processo é `/home/wrfprod/wrfm`. Alla fine di ogni run ,la directory dovrebbe essere vuota.

Altro file importante per il sistema é `/usr/local/wrfm/wrfm.toml` che contiene la configurazione del servizio.
In questo file é possibile configurare i parametri di accesso al server mail CIMA per l'invio delle mail di monitoraggio,
ed i parametri per l'accesso a tutti i server utilizzati dal servizio.

Anche questo file, se fosse necessario recuparlo, si puó trovare qui: https://github.com/meteocima/ol-2021/blob/master/wrfm.toml

## Chiavi ssh

Il sistema utilizza queste chiavi SSH per  accedere ai vari server:

* Galileo 100 - /root/.ssh/id_rsa.galileo.2020
* Server CIMA 67 per delivery Continuum - /root/.ssh/id_rsa
* cfftp.arpal.liguria.it per delivery ARPAL - /root/.ssh/id_rsa.parodiproject
* server AWS per delivery ARPAP, meteohub ecc. - /home/wrfprod/.ssh/id_rsa.wrfprod
* Server per delivery Val d'Aosta - /root/.ssh/id_rsa.parodiproject










