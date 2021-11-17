1) verificare presenza GFS

- controllare nella directory archivio GFS (a)
- se i files sono mancanti, provare a riscaricare con gfsdn (b), altrimenti passare a verifica 2)
- se gfsdn dà errore, avvisare stakeholders che la run non sarà consegnata (c)
- se gfsdn ha successo, riavviare da capo il processo di WPS su Dumbo (d)

2) controllare se è possibile collegarsi a Galileo 100

- provare ad eseguire il login a Galileo 100 tramite ssh. (e)
- se il login ha successo, passare a verifica 3), 
- altrimenti, contattare Lanucara via whatsapp ed avvisarlo del 
problema di login. In caso Lanucara risponda e risolva il problema, riavviare 
da capo il processo di WPS su Dumbo

3) verificare se è in esecuzione il processo principale WRF su G100 (f)

- se il processo è in esecuzione correttamente, procedere a 4)
- altrimenti, contattare Lanucara via whatsapp ed avvisarlo del 
fatto che la run non gira. In caso Lanucara risponda e risolva il problema, 
riavviare la run WRF su G100 (g)

4) controllare se i processi UPP stanno girando correttamente su G100

- Attendere circa 10 min, verificare che nella coda slurm appaiano 
processi con nome UPPn. (f)
- Se appaiono, procedere al punto 5, altrimenti provare a resettare l'ambiente 
UPP su G100, e dopodichè riavviare il monitor sulla 213 (h)

5) verificare che i processi UPP producano i file risultanti
- Se li produce, procedere al punto 6, altrimenti provare a resettare l'ambiente 
UPP su G100, e dopodichè riavviare il monitor sulla 213 (h)

6) Controllare il log del monitor sulla 213, verificare che stia tentando di eseguire i processi UPP e che stia scaricando i risultati. (i)
Se li sta scaricando, procedere alla verifica 7). Altrimenti contattare Lanucara e segnalare il problema di download

7) Verificare che i risultati siano uploadati sulla nostra macchina AWS (l), e che siano creati i file degli indici correttamente. Verificare che i file siano caricati anche su Dewetra (m) e server VdA (n) e server ARPAL (g).
Se i file non sono caricati su macchina AWS o su Dewetra, scrivere mail a Pintus e segnalare il problema.
Se i file non sono caricati sulla macchina VdA o ARPAL, provare a scrivere a VdA  o ARPAL o sentire Pintus


a) su 213: ls -l /var/local/gfs/2021/10/11/0000/ol
(48 files grib da ~24M)

b) su 213, come user wrfprod: /usr/local/gfs/gfsdn2 ol 48

c) inviare mail a: 	
davide.sacchetti@arpal.liguria.it
federico.cassola@arpal.liguria.it
meteo.arpa@arpa.piemonte.it
chiara.deluigi@arpa.piemonte.it
simone.gabellani@cimafoundation.org
luca.ferraris@cimafoundation.org
cosimo@acrotec.it
ops@cimafoundation.org

d) su dumbo, come user root: /root/wps-g100.sh

e) su 213, come user wrfprod: ssh -i ~/.ssh/id_rsa.galileo.2020 a07cim00@login04-ext.g100.cineca.it

f) su g100: squeue -u a07cim00

g) su g100: bash scripts/setReservation.sh 

h) vedi istruzioni complete su https://github.com/meteocima/documentazione/wiki/Descrizione-della-run-Open-Loop#ricreare-lambiente-upp-da-capo-su-g100

i) su 213: sudo journalctl -u wrfm -n 215 -f

l) su 213, come user wrfprod: ssh -i ~/.ssh/id_rsa.wrfprod wrfrepo@54.194.166.92 ls -l repository/ 
49 files grib fra 50 e 60 Mb l'uno. 4 file indexN.txt, che devono contenere nomi file della dozzina N

m) 

n) su 213, come user wrfprod: sftp -i ~/.ssh/id_rsa.parodiproject cf-acrotec@77.43.36.2 <<EOF
ls ../WRF  
exit
EOF

g)  su 213, come user wrfprod: sudo sftp -i /root/.ssh/id_rsa.parodiproject cima@cfftp.arpal.gov.it <<EOF
ls WRF  
exit
EOF
