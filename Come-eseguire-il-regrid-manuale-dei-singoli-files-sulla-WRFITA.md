__Attenzione! Solo il comando per il dominio 2 x 213 é stato testato__

# Sulla 213

## Dominio 2

Il processo va eseguito come utente `antonio`. Il comando va inserito su una sola linea. Qui é diviso per renderlo leggibile:

```bash
cd /home/antonio/wrf_liguria/regrid_wrf; cdo -f nc4c setreftime,2000-01-01,OO:OO:OO -setcalendar,standard 
-remapbil,/home/wrfprod/cdo_wrfita-d02_grid_75.txt -selgrid,1 
/var/local/wrfita/wrfD02-<DDMMYYYY_HH (1)>UTC/auxhist23_d02_<YYYY-MM-DD_HH (2)>\:00\:00 
/home/antonio/wrf_liguria/regrid_wrf/rg_wrfita-<DDMMYYYY_HH (1)>UTC/sft_rftm_rg_wrfita_aux_d02_<YYYY-MM-DD_HH (2)>_<NN>
```

(1) questo formato va sostituito con la data/ora di inizio della forecast. < e > non devono far parte del testo finale

(2) questo formato va sostituito con la data/ora specifica del file che si vuole elaborare

NN rappresenta il numero sequenziale del file che si vuole rigrigliare


## Dominio 3

Il processo va eseguito come utente `antonio`. Il comando va inserito su una sola linea. Qui é diviso per renderlo leggibile:

```bash
cd /home/antonio/wrf_liguria/regrid_wrf; cdo -f nc4c setreftime,2000-01-01,OO:OO:OO -setcalendar,standard 
-remapbil,/home/wrfprod/cdo_wrfita-d03_grid_25.txt -selgrid,1 
/var/local/wrfita/wrf-<DDMMYYYY_HH (1)>UTC/auxhist23_d03_<YYYY-MM-DD_HH (2)>\:00\:00 
/home/antonio/wrf_liguria/regrid_wrf/rg_wrfita-<DDMMYYYY_HH (1)>UTC/sft_rftm_rg_wrfita_aux_d03_<YYYY-MM-DD_HH (2)>_<NN>
```

(1) questo formato va sostituito con la data/ora di inizio della forecast. < e > non devono far parte del testo finale

(2) questo formato va sostituito con la data/ora specifica del file che si vuole elaborare

NN rappresenta il numero sequenziale del file che si vuole rigrigliare


# Su Typhoon

## Dominio 2

Il processo va eseguito come utente `wrfprod`. Il comando CDO va inserito su una sola linea. Qui é diviso per renderlo leggibile:

```bash
ml CDO; 
ncks -O -x -v P_PL,C1H,C2H,C3H,C4H,C1F,C2F,C3F,C4F /data/safe/wrfita/results/wrfD02-<DDMMYYYY_HH (1)>UTC/auxhist23_d02_<YYYY-MM-DD_HH (2)>\:00\:00;
cdo -f nc4c setreftime,2000-01-01,OO:OO:OO -setcalendar,standard 
  -remapbil,/data/safe/wrfita/bin/cdo_wrfita-d02_grid_75.txt -selgrid,1 
  /data/safe/wrfita/results/wrfD02-<DDMMYYYY_HH (1)>UTC/auxhist23_d02_<YYYY-MM-DD_HH (2)>\:00\:00 
  /data/safe/wrfita/regrid_wrf/rg_wrfita-<DDMMYYYY_HH (1)>UTC/sft_rftm_rg_wrfita_aux_d02_<YYYY-MM-DD_HH (2)>_<NN>
```

(1) questo formato va sostituito con la data/ora di inizio della forecast. < e > non devono far parte del testo finale

(2) questo formato va sostituito con la data/ora specifica del file che si vuole elaborare

NN rappresenta il numero sequenziale del file che si vuole rigrigliare


## Dominio 3

Il processo va eseguito come utente `wrfprod`. Il comando CDO va inserito su una sola linea. Qui é diviso per renderlo leggibile:

```bash
ml CDO; 
ncks -O -x -v P_PL,C1H,C2H,C3H,C4H,C1F,C2F,C3F,C4F /data/safe/wrfita/results/wrf-<DDMMYYYY_HH (1)>UTC/auxhist23_d03_<YYYY-MM-DD_HH (2)>\:00\:00;
cdo -f nc4c setreftime,2000-01-01,OO:OO:OO -setcalendar,standard 
  -remapbil,/data/safe/wrfita/bin/cdo_wrfita-d03_grid_25.txt -selgrid,1 
  /data/safe/wrfita/results/wrf-<DDMMYYYY_HH (1)>UTC/auxhist23_d03_<YYYY-MM-DD_HH (2)>\:00\:00 
  /data/safe/wrfita/regrid_wrf/rg_wrfita-<DDMMYYYY_HH (1)>UTC/sft_rftm_rg_wrfita_aux_d03_<YYYY-MM-DD_HH (2)>_<NN>
```

(1) questo formato va sostituito con la data/ora di inizio della forecast. < e > non devono far parte del testo finale

(2) questo formato va sostituito con la data/ora specifica del file che si vuole elaborare

NN rappresenta il numero sequenziale del file che si vuole rigrigliare
