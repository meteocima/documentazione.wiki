Il numero di processori è configurato tramite questo set di costanti:

```go
// geogrid.exe
const GeogridProcCount int = 36

// metgrid.exe
const MetgridProcCount int = 36

// wrf.exe
const WrfProcCount int = 84

// da_wrfvar.exe
const WrfdaProcCount int = 50

// real.exe
const RealProcCount int = 36
```

Per variare il numero di processori è necessario ricompilare lo script:

```bash
# diventare wrfprod
sudo su wrfprod

# in questa directory c'è una copia dei sorgenti
cd /home/wrfprod/src/wrfita

# caricare il compilatore golang
source "/home/wrfprod/.gvm/scripts/gvm"

# compilare l'eseguibile, (in questo esempio, alterando il valore dei 
# processori per real.exe e wrf.exe a 24 e 36):
go build -o wrfita -ldflags="-X main.RealProcCount=24 -X main.WrfProcCount=36" .

# alla fine del comando precedente, dovreste avere nella stessa directory
# un file eseguibile chiamato wrfita. Le costanti che non specificate, mantengono il 
# valore che hanno nei sorgenti (attualmente, il valore che vedete qui sopra)
# potete procedere con il deploy in questo modo. Potete verificare il numero di 
# processori che avete configurato usando
./wrfita -q


# ridiventare il proprio normale utente:
exit

# fermare il servizio di sistema:
sudo systemctl stop wrfita

# copiare il nuovo eseguibile (se volete, fate una copia dell'esistente in modo da 
# poterlo ripristinare in caso di problemi)
sudo cp /home/wrfprod/src/wrfita/wrfita /usr/local/bin/wrfita

# avviare il servizio di sistema con il nuovo eseguibile:
sudo systemctl start wrfita

# a questo punto, il servizio è pronto per essere lanciato con le solite modalità
```


Alcune altre note:

1) il numero di processori di wrf.exe è da considerare 'per nodo', e viene automaticamente moltiplicato per 2 o 3 in base al numero di nodi che si usano in una run.


2) da_wrfvar.exe viene eseguito in parallelo sui 3 server, ogni server esegue indipendentemente uno o più dei domini, con questo criterio:
* run ad 1 server: tutti e 3 i domini su timoteo (in serie)
* a 2 server: 1 e 3 su timoteo (in serie), 2 su jimcorvo
* a 3 server: 1 su timoteo, 2 su jimcorvo, 3 su dumbo 



