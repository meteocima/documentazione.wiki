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
go build -o wrfita -ldflags="-X main.RealProcCount=24 -X main.WrfProcCount=36"

# alla fine del comando precedente, dovreste avere nella stessa directory
# un file eseguibile chiamato wrfita. Le costanti che non specificate, mantengono il 
# valore che hanno nei sorgenti (attualmente, il valore che vedete qui sopra)
# potete procedere con il deploy in questo modo:

# ridiventare il proprio normale utente:
exit

# fermare il servizio di sistema:
sudo systemctl stop wrfita

# copiare il nuovo eseguibile (se volete, fate una copia dell'esistente in modo da 
# poterlo ripristinare in caso di problemi)
sudo cp wrfita /usr/local/bin/wrfita

# avviare il servizio di sistema con il nuovo eseguibile:
sudo systemctl start wrfita

# a questo punto, il servizio è pronto per essere lanciato con le solite modalità
```