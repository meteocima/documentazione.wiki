Collegarsi alla 213

## Per visualizzare il log delle run:

DA:
```bash
sudo journalctl -u wrfda -n 2000 -f
```

OL:
```bash
sudo journalctl -u wrfm -n 2000 -f
```

DA-Ita:
```bash
sudo journalctl -u wrfita -n 2000 -f
```

## Per riavviare i servizi dei monitor:

DA:
```bash
sudo systemctl restart wrfda
```

OL:
```bash
sudo systemctl restart wrfm
```

DA-Ita:
```bash
sudo systemctl restart wrfita
```

## Per far partire una run:


DA:
```bash
wget http://localhost:8091/api/da/YYYYMMDDHH/HOURS
```
_sostituire data/ora con quella appropriata, ed HOURS con il numero di ore totale della run +6ore per l'assimilazione (es. 54 per fare 48 ore)_


OL:
```bash
wget -O - http://localhost:8082/api/monitor-today

```
_questa chiamata rilancia in automatico la run della giornata corrente_


DA-Ita:
```bash
wget -O - http://localhost:8095/api/da/YYYYMMDDHH/HOURS/3/NUMSERVERS
```
_sostituire data/ora con quella appropriata, ed HOURS con il numero di ore totale della run (le ore aggiuntive per l'assimilazione sono calcolate in automatico)_
_Sostituire NUMSERVERS con il numero di server che si vuole utilizzare da 1 a 3. I server utilizzati sono_:
1) timoteo
2) timoteo e jimcorvo
3) dumbo, timoteo e jimcorvo


## Per rilanciare i processi UPP:

__per la da usare:__

```bash
wget -O - http://localhost:8091/api/upp/YYYYMMDDHH/a/START/END
```

_sostituire data/ora con quella appropriata, ed HOURS con il numero di ore totale della run. START è la prima ora da rielaborare, END l'ultima (indicate come progressivo dalla ora 0 della run fino alla 48). Il parametro /a/ è ignorato_

__per la da ita usare:__
```bash
wget -O - http://localhost:2021/api/out/postproc-today-redo/<HOUR> 
```
per la run delle 00, oppure per la run delle 12, usare:
```bash
wget -O - http://localhost:2021/api/out/postproc-today-12-redo/<HOUR> 
```

__e per la OL usare:__
```bash
wget -O - http://localhost:8082/api/upp/YYYYMMDDHH/a/START/END
```

per la OL, il comando precedente funziona solo se la run è ancora in corso, altrimenti
è necessario fare prima:
 
```bash
wget -O - http://localhost:8082/api/start-today
```

per riavviare la run odierna ma in una modalità "spenta", che esegue solo gli upp 
quando attivati manualmente con chiamate a /app/upp

## Nota sulla OL.

Mentre le due run DA gestiscono direttamente i processi WRF, ed è quindi sufficiente far ripartire il monitor per rilanciare il tutto, per la run OL il monitor è un semplice "osservatore" che si limita a scaricare i risultati man mano che li trova e lanciare per ognuno i processi UPP su Galileo.
Per far ripartire WPS e run su Galileo, è necessario collegarsi a Dumbo e lanciare come root questo processo:

```bash
sudo /root/wps19.sh
```

fare attenzione perchè questo script rilancia, alla fine del WPS per la OL, anche la run ITA. Commentare il comando alla fine dello script nel caso lo si debba lanciare a mano.
