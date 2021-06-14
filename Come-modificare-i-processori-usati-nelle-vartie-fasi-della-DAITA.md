Il numero di processori è configurato tramite questo set di costanti:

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

Per variare il numero di processori è necessario ricompilare lo script:

# diventare wrfprod
sudo su wrfprod
# in questa directory c'è una copia dei sorgenti
cd /home/wrfprod/src/wrfita

go build -o wrfita -ldflags="-X main.RealProcCount=24"