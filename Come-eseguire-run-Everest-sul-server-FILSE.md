* Preparare initial e boundary:
```    
    cd /data/safe/everest.galizia/WPS

+++ eventualmente rm -rf output/* +++++

    wps.sh YYYYMMDDHH

+++ prova a capire come lavorare con l'arguments, così fai più date insieme +++++

    mv output/YYYYMMDDHH ../workdir/inputs/
    cd ../workdir
```
* modificare workdir/inputs/arguments.txt ed inserire la data che si vuole eseguire, nel formato YYYYMMDDHH
** per fare più date nello stesso run, aggiungi in sequenza diverse date (ma preparati WPS e obs prima!)

* scaricare i file di osservazioni necessari per tutte le date richieste:
```
ml gcc-8.3.1/WRF-KIT
lexisdn YYYYMMDDHH WRFITDPC
mv WRFDA/* observations/
```

* eseguire la simulazione WRF:
```
ml gcc-8.3.1/WRF-KIT
ml aocl-2.2-5_gcc
nohup ./wrfda-runner -p DA . & +++ modifica Anto per avere i log salvati e la shell che può "scadere"
```

* I risultati si troveranno nella directory YYYYMMDDHH/wrfHH.

* istruzioni dettagliate per il progetto LEXIS su https://github.com/meteocima/risico-chain-from-start-to-end/blob/main/walk-through.md