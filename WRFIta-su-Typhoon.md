# Directories

Tutti file delle run, eccetto i moduli di sistema, sono contenuti sotto /data/safe/wrfita.
Da qui in poi, se non esplicitamente indicato, tutte le directory saranno intese a partire da /data/safe/wrfita.

* workdir - contiene le work directory di tutte le fasi delle run. Al suo interno, contiene 
una sottodirectory per ogni run, i cui nomi sono nel formato 2023-07-14-06. La data ed ora indicata sono quelle di partenza del WPS. 

* workdir/upp - ha al suo interno una directory per ogni data che contiene tutte le work directory del postprocessing con UPP. Ogni file orario prodotto viene elaborato in una sua sotto directory specifica, nominata con il numero progressivo dell'ora

* bin - contiene tutti i binari go dei processi di monitoraggio, script bash utilizzati per lanciare le run, e file di configurazione delle varie parti del sistema. In particolare abbiamo:
  - cdo_wrfita-*.txt - Files di configurazione del regrid con cdo
  - hostfile - file contenente i nodi di calcolo usati per le run
  - *.template - template delle varie namelist per le fasi
  - run-today-job-00.sh run-today-job-12.sh - script bash per lanciare le run
  - run-upp.sh - script bash per eseguire il processo UPP
  - send_to_dds_ita.sh - script bash che esegue il postprocessing finale dei files AUX per dewetra
  - wrfda-2021.toml - file di configurazione del processo go per l'esecuzione del postprocessing UPP
  - wrfda.toml - file di configurazione del processo go del monitor principale
  - wrfita - binario del processo go del monitor principale
  - wrfita-2021 - binario del processo go per l'esecuzione del postprocessing UPP

* summer,fall,winter,spring - matrici di covarianza per la da
* wrfda-ita, wrfda-ita-12 - contengono i file grib risultanti dal postprocessing UPP, per le run rispettivamente delle 00 e 12. A regime i files non saranno copiati piú in queste directories ma saranno caricati sulla nostra macchina AWS
* regrid_wrf - contiene i file netcdf risultanti dal postprocessing cdo per la delivery a dewetra. A regime i files non saranno copiati piú in queste directories ma saranno caricati sulla 19

# Software

I software utilizzati sono:

* WPS 4.1 - /home/wrfprod/modules/sw/WPS/WPS-4.1-smooth
* WRF 4.1.5 - /home/wrfprod/modules/sw/WRF/WRF-4.1.5-cima
* WRFDA 4.1.5 - /home/wrfprod/modules/sw/WRFDA/WRFDA-4.1.5-cima

Librerie utilizzate per WPS

JasPer/4.0.0 - /home/wrfprod/modules/sw/JasPer/jasper-4.0.0
libpng/1.6.39 - /home/wrfprod/modules/sw/libpng/libpng-1.6.39/

Moduli di sistema per le librerie netcdf e hdf5 ecc.: 

* gcc-8.3.1/WRF-KIT2
* aocl-2.2-5_gcc

Per il postprocessing sono utilizzati UPP, CDO ed NCO:

* CDO/1.7.2 - /home/wrfprod/modules/sw/CDO/cdo-1.7.2/
* NCO/5.1.3 - /home/wrfprod/modules/sw/NCO/nco-5.1.3/
* UPP/3.2 - /home/wrfprod/modules/sw/UPP/UPPV3.2/

Tutti i suddetti software e librerie sono caricabili con il seguente comando:
```
ml WRFITA/3.0.0
```

# Schedulazione

La schedulazione avviene tramite cron, dal nodo wn01.

Lo script /data/safe/wrfita/bin/run-today-job-00.sh viene eseguito alle 01:00 UTC.
Lo script /data/safe/wrfita/bin/run-today-job-12.sh viene eseguito alle 13:00 UTC.

Per eseguire una delle run manualmente, utilizzare screen dal nodo wn01, oppure in alternativa aggiungere una riga adhoc alla crontab, avendo cura di rimuoverla una volta partita la simulazione.

# Utenti

Tutto il sistema viene eseguito come utente `wrfprod`. Tutti i files e le directory sono inoltre di proprietá
del gruppo `meteo`.

Per gestire la schedulazione, riavviare o killare i processi, ci si deve collegare come utente wrfprod, é necessario creare una chiave ssh ed inviarmi la parte pubblica, in modo da autorizzarla.

I files e le directory possono essere letti o scritti da ogni utente del gruppo `meteo`

Il login avviene al nodo di login, con indirizzo 130.251.104.81. Da lí si puó passare al primo nodo di calcolo, dove girano i processi Go, dando `ssh wn01`


# Logs

I log di ogni run sono divisi in due files che si trovano all'interno della directory principale.
Il primo file contiene il log del postprocessing con cdo, e si chiama YYYYMMDDYY.log.out, dove la data si riferisce a quella della prima assimilazione.
Il secondo file contiene il log del postprocessing con UPP, e si chiama YYYYMMDDHH-UPP.log.out , dove la data si riferisce a quella della forecast.

# Processi

I due processi principali sono `wrfita`, che esegue il postprocessing con cdo, e `wrfita-2021`, che lo esegue con UPP.

# Comandi utili

* Per killare una run, usare `pkill wrfita`
* Per rilanciare una run, usare i comandi /data/safe/wrfita/bin/run-today-job-00.sh o /data/safe/wrfita/bin/run-today-job-12.sh. E' opportuno eseguirli all'interno di screen per evitare che la run si interrompa alla chiusura del terminale. 
* Per rilanciare una run in una data arbitraria, usare il comandi /data/safe/wrfita/bin/run-today-job.sh 'YYYY-MM-DD' 'hh'. E' opportuno eseguirli all'interno di screen per evitare che la run si interrompa alla chiusura del terminale. 

* Per rilanciare un postprocess UPP, caricare il modulo WRFITA e poi usare ```bin/run-upp.sh 'progr ora' 'dir sorgente' 'data + ora'```
* Per rilanciare un postprocess CDO, caricare il modulo WRFITA e poi usare ```bin/postproc-aux YYYYMMDDHH 'progr ora'```

* per rilanciare il download gfs, usare il comado /home/wrfprod/bin/nc-gfs HH dal cron o da screen
