La run WRFITA effettua le seguenti deliveries:

* delivery netcdf su server AWS 
* delivery netcdf su Dewetra
* delivery grib su server AWS 
* delivery su 67

## delivery netcdf su server AWS e Dewetra

I files AUX sono rigrigliati mano a mano che vengono prodotti da WRF, utilizzando `cdo remapbil`
con questi modelli: /home/wrfprod/cdo_wrfita-d02_grid_75.txt e /home/wrfprod/cdo_wrfita-d03_grid_25.txt
rispettivamente per il dominio 2 e 3

Vengono inoltre eseguiti `cdo setreftime,2000-01-01,00:00:00` e `setcalendar,standard`.

I file risultanti da questi comandi sono salvati in /var/local/wrfita/wrfD02-<DATA> e /var/local/wrfita/wrf-<DATA>
in base al dominio.

Una volta completata la run e regrigliati tutti gli AUX come descritto sopra, viene eseguito questo scripts bash:
[send_to_dds_ita.sh](https://github.com/meteocima/wrfita/blob/master/scripts/send_to_dds_ita.sh)
che prende tutti i file precedentemente regrigliati, ne fa il merge in un unico file, calcola e aggiunge le variabili
RH2 e RAINSUM e dopodiché:

* Per il dominio 2, esegue l'upload del file sulla 19, nel percorso /share/archivio/experience/data/MeteoModels/WRF_DA_ITA_d02
* Per il dominio 3, esegue l'upload del file sulla 19, nel percorso /share/archivio/experience/data/MeteoModels/WRF_DA_ITA_d03 ed inoltre 
esegue l'upload del file sulla macchina AWS, nel percorso /share/wrf_repository/wrfita0000 o /share/wrf_repository/wrfita1200 (in base all'orario della run)

I file devono essere chiamati rg_wrfita_d03-YYYYMMDDHHNN_HHNNUTC.nc e rg_wrfita_d02-YYYYMMDDHHNN_HHNNUTC.nc


## delivery su 67

Solo per la run delle 00, i file AUX del dominio 3 vengono copiati, mano a mano che sono prodotti, nella
directory /home/silvestro/Flood_Proofs_Italia2p0/MeteoModel/WrfDA/ della macchina 67.
I file di destinazione devono mantenere lo stesso nome dei file AUX originali di WRF

## delivery grib su server AWS

I files wrfout sono rigrigliati mano a mano che vengono prodotti da WRF, utilizzando UPP versione 4.1.
Per ogni file wrfout prodotto, viene eseguito il regrid utilizzando questo script:

```bash
/usr/local/wrfita-2021/run-upp.sh <num. progressivo ora wrfout> <path completo wrfout>
```

Lo script si puó trovare anche [qui](https://github.com/meteocima/wrfita/blob/2021/scripts/run-upp.sh)

Lo script produce in output un file chiamato `WRFPRS<NUM PROGR ORA>.d03`. Di questo file deve essere 
eseguito l'upload sulla macchina AWS, rinominandolo `wrfcima_YYYYMMDDHH-<NUM PROGR ORA>.grb2`.
La directory in cui copiare il file é `/share/wrfda-ita-12` per la run delle 12
e `/share/wrfda-ita` per la run delle 00.

La delivery é attualmente eseguita in 4 fasi, ognuna composta da 12 ore (la prima fase comprende in piú anche l'ora 0)
al completamento dell'upload dei files per tutte le ore di ogni fase, deve essere creato e caricato nella stessa directory della macchina AWS
un file chiamato indexN.txt dove N rappresenta il progressivo della fase, partendo da 0.

Questi file index devono contenere al loro interno il nome di tutti i files della fase, uno per riga.

I client scaricano i files dalla macchina AWS via http, usando autenticazione HTTP basic, ed una URL differente in base alla run delle 12 o delle 00. I singoli files di una fase possono essere scaricati solo dopo che il relativo file indexN.txt sia stato trovato presente sulla macchina.

UPP puó essere utilizzato sulla macchina Filse dopo aver caricato il relativo modulo con `ml UPP`. É importante utilizzare 
la versione 4.1 perché risolve alcuni problemi ai files grib che ci segnaló CINECA. La versione 4.1 presente sulla macchiona Filse o quella sulla 213 sono state riconfigurate appositamente per soddisfare le richieste di CINECA.

Sempre per lo stesso motivo, é importante eseguire questo comando sui file finali prodotti da UPP:

```bash
grib_set -s "Di=2500000,Dj=2500000" <input file> <output file>
```

Lo script run-upp linkato sopra include giá questo comando.



## come accedere ai vari server

Il sistema utilizza queste chiavi SSH per accedere ai vari server:

    Accesso a 19, timoteo, jimcorvo, dumbo, come utente wrfprod - /home/wrfprod/.ssh/id_rsa.wrfprod
    Accesso a drihm, come utente antonio - /home/wrfprod/.ssh/id_rsa.parodiproject
    server AWS per delivery ARPAP, ARPAL, meteohub ecc. - /home/wrfprod/.ssh/id_rsa.wrfprod
    Server CIMA 67 per delivery Continuum - /home/wrfprod/.ssh/id_rsa_idro

