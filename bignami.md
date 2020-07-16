# Bignami processi GO di gestione delle run

# wrfm (branch dewetra)

* gira su galileo. Ogni giorno approssimativamente dalle 6:00 alle 9:00? (probabilemtne meno)

* per loggarsi su galileo, dalla 213, usare 'ssh edanovar@login.galileo.cineca.it -i /root/.ssh/id_rsa.parodiproject'

* cartella di lavoro: $WORK\wrf_00

* file di stdout: rsl.out.nnnn (dove nnnn è il numero del nodo di calcolo)

* file di stderr: rsl.error.nnnn (dove nnnn è il numero del nodo di calcolo)
    (in effetti questi file sembrano uguali agli out)

* file di input:

    * Dati global

* file di output: 

  - File auxhist: rappresentano i dati di previsione meno dettagliati (solo con
  alcune variabili, mancano livelli verticali ecc.)
  auxhist23_d01_2019-06-12_02:00:00 (dove le cifre dopo d rappresentano il numero del dominio, e la data 
  finale indica l'orario oggetto della previsione)

  - File worfout: rappresentano i dati di previsione completi 
  wrfout_d01_2019-06-11_00:00:00 (dove le cifre dopo d rappresentano il numero del dominio, e la data 
  finale indica l'orario oggetto della previsione)

  - File worfrst: sono i file di reset. Vengono salvati ogni 6 ore di previsioni e consentono di far 
  ripartire i calcoli da quell'ora se necessario. 

* Il processo si configura tramite il file script sbatch $WORK\wrf_00\scriptWrf. Questo file viene generato (tramite altri script sh) all'avvio di ogni run, utilizzando il template 'scriptWrf.template'. In particolare, in questo template viene sostituita la "reservation" appropriata da usare per la giornata. Lo script configura fra le altre cose il numero di nodi da utilizzare per la run e gli indirizzi email a cui inviare i report di inizio e fine processo.

* Reservation su galileo: Cineca alloca giornalmente le ore di calcolo assegnate ai vari processi. Ogni allocazione possiede un particolare codice, da inserire negli SBATCH. E' possibile visualizzare un elenco delle allocazioni usando il comando 'sinfo -T'

* Il processo di calcolo viene lanciato su Galileo, via ssh, dallo script bash di preprocessing che gira su Dumbo. Tramite ssh, viene eseguito lo script '/gpfs/work/CIM18_prod/wrf_00/setReservation.sh'.
Lo script bash di preprocessing che gira su Dumbo è `/root/wps.sh` e viene lanciato scheulato su cron da Dumbo alle ore 04:30 tutti i giorni.


Questo script si occupa di:

1) preparare lo script scriptWrf.sh (quello che lancia poi la run vera e propria) partendo dal template e sostituendo l'allocazione con quella corretta per il giorno.

2) lanciare la run wrf tramite sluro lanciare scriptWrf.sh

3) preparare lo script run_upp partendo dal template '~/UPPV2.2/run_upp.template' e sostituendo l'allocazione con quella corretta per il giorno.


* monitoraggio ed orchestrazione: sulla 213 gira il processo golang chiamato wrfm,
    configurato come servizio systemd. Il binario è in /usr/local/bin/wrfm. 
    Lo script systemd è in /etc/systemd/system/wrfm.service.
    Il servizio viene stoppato via crontab, ogni giorno alle 3:00, e rilanciato alle 3:05.
    Esegue solamente il monitoraggio della produzione degli output.

* preprocessing

Il preprocessing avviene su dumbo. viene eseguito lo script /root/wps.sh
che è schedulato su cron tutti i giorni alle 04:30. Questo processo:

- lancia via ssh /gpfs/work/CIM18_prod/wrf_00/clean.sh che 
    cancella i file di output della run del giorno precedente.
- cancella i dati globali del giorno prima (da togliere)
- scarica i dati globali GFS utilizzando lo script golang "download"
- esegue localmente geogrid, ungrib, avg_tsfc, metgrid, real

* postprocessing

Il postprocessing viene eseguito sulla 213, controllato dal processo golang di monitoraggio.
    
- per ogni file AUX ricevuto da Galileo, viene eseguito un regrid utilizzando
"cdo" (climate data operators https://code.mpimet.mpg.de/projects/cdo/).
una volta ricevuto ed elaborato l'ultimo file AUX, vengono caricati tutti assieme sulla 19 (la macchina dove gira Dewetra)

- per ogni file OUT ricevuto, viene eseguito il processo UPP lanciando, tramite ssh, lo script script_upp.sh su galileo. Questo script ripulisce le cartelle di postprocessing ed elabora ulteriormente il file che era stato preparato dallo script "setReservation", producendo in output uno script differente per ogni ora di previsione elaborata (questi script sono nella cartella UPPV2.2).
Il monitor golang esegue quindi su Galileo lo script appena creato (uno per ogni ora).
Il monitor golang invia quindi i file risultanti via sftp ad Arpal e Regione Val d'Aosta

# WRFDA (branch wrfda (in futuro wrfita))

contiene i dati radar per assimilazione
vedere systemd service omonimo

* gira su dumbo. La workfolder è /home/arpal/<ora inizio>/wrfArpal2.5km

    - run dalle 11:30 - 17:30
    

* questa run è gestita interamente dallo script go, che gira con nome del processo wrfda.
* Lo script di configurazione dello script golang è in /usr/local/wrfda/wrfda.toml
* lo script go esegue i seguenti step:
- scarica i file GFS 
- fa una copia di salvataggio dell'ultima run su <WORKFOLDER>.old
- prepara la namelist di preprocessing in base al template, e la copia su Dumbo
- esegue il preprocessing via ssh su dumbo, lanciando gli eseguibili geogrid, ungrib, avg_tsfc, metgrid
- prepara la namelist di run in base al template, e la copia su Dumbo


Per ogni ciclo di assimilazione previsto, vengono eseguiti i seguenti step:

- esegue su Dumbo wrf.exe, su 81 processi, solo per tre ore
- esegue real su dumbo usando mpiexec per eseguire su 36 processi, producendo in output i file wrfinput_d<num dominio>
- scarica i file del radar dalla 19
- converte i dati radar dal formato tiff ad un formato appropriato per worf
- copia i dati radar su Dumbo
- separatamente per ogni dominio:
        esegue la preparazione ed upload su dumbo di una namelist separata.
        esegue su dumbo da_wrfvar.exe per assimilare i dati radar (su 49 processi per il dominio n°3 e su 36 processi per gli altri)
        
- solo per il dominio n°1, esegue su Dumbo da_update_bc.exe, aggiorna le boundary condition in modo da 
    renderle coerenti con i dati dei radar appena assimilati.

Conclusa la fase di assimilazione dei dati del radar:

- lancia il processo di monitoraggio che fa il polling dei file di output (monitoriaggio file output come su wrfm)
- esegue su Dumbo wrf.exe, su 81 processi per la run finale.

Il postprocessing viene eseguito sulla 213, controllato dal processo golang di monitoraggio.

- per ogni file AUX ricevuto da Galileo, viene copiato sulla macchina 213, nella directory
'wrf_liguria'. Una volta ricevuto ed elaborato l'ultimo file AUX, vengono caricati tutti assieme sulla 19 (la macchina dove gira Dewetra)

- per ogni file OUT ricevuto, viene eseguito il processo UPP lanciando, tramite ssh, lo script script_upp.sh su galileo. Questo script ripulisce le cartelle di postprocessing ed elabora ulteriormente il file che era stato preparato dallo script "setReservation", producendo in output uno script differente per ogni ora di previsione elaborata (questi script sono nella cartella UPPV2.2).
Il monitor golang esegue quindi su Galileo lo script appena creato (uno per ogni ora).
Il monitor golang invia quindi i file risultanti via sftp ad Arpal e Regione Val d'Aosta


+++ AGGIUNGERE UPP E POSTPROCESS...

#


# SLURM

* I processi di calcolo sono lanciati tramite script shell, inserendo comandi SLURM sotto forma di commenti taggati #SBATCH. Es. #SBATCH --mem=118000
configura la memoria da utilizzare nel processo.

* scancel
'scancel <JOBID>' consente di killare un job con id <JOBID>

* squeue
'squeue -u edanovar' elenca tutti i processi di calcolo attivi su galileo, completi di JobId, stato, elenco dei nodi utilizzati

* sbatch
'sbatch <NOMESCRIPT>' esegue uno script SLURM contenente opzione #SBATCH.
Indica nell stdout il JobId del nuovo job in esecuzione

* sinfo
sinfo consente di visualizzare informazioni sullo stato dell'account su
Galileo. 'sinfo -T' visualizza le allocazioni giornaliere.
'sinfo -a' visualizza lo stato delle partizioni di calcolo presenti nel sistema. 



# Matrici di covarianza

* girano su timoteo
* lanciare con /home/arpal/allMoloc.sh. Qeusto script lancia a sua volta 62 script che lanciano una run 
    per le 06 e 18 di ogni giorno di luglio. Il nome di questi script è wps25sky_earth.sh
* la workfolder di tutte queste run è /mnt/earth/<stagione>/<yyyymmddhh>
* una volte finite tutte queste run, va lanciato /mnt/earth/<stagione>/<dominio>/gen_be_wrapper.ksh
    per ognuno dei domini definiti nel modello. 
* Questo script genererà, utilizzando l'output di tutte le run precedenti, i file /mnt/earth/<stagione>/be_2.5km_<dominio>. Tali
    file saranno passati a wrf durante la run wrfda.