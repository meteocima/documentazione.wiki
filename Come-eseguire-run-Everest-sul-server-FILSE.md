* Preparare initial e boundary:
```    
    cd /data/safe/everest.galizia/WPS
    wps.sh YYYYMMDDHH
    Singularity> cp -rvp /wpswd/* /cmd
    Singularity> cd /cmd
    Singularity> bash common-start.sh
    Singularity> exit
    cp -rv cmd/inputs/YYYYMMDDHH ../workdir/inputs/
    cd ../workdir
```
* modificare workdir/inputs/arguments.txt ed inserire la data che si vuole eseguire, nel formato YYYYMMDDHH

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
./wrfda-runner -p DA .
```

* I risultati si troveranno nella directory YYYYMMDDHH/wrfHH.

* istruzioni dettagliate per il progetto LEXIS su https://github.com/meteocima/risico-chain-from-start-to-end/blob/main/walk-through.md