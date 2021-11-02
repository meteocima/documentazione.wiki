1) verificare presenza GFS

- controllare nella directory archivio GFS (a)
- se i files sono mancanti, provare a riscaricare con gfsdn (b), altrimenti passare a verifica 2)
- se gfsdn dà errore, avvisare stakeholders che la run non sarà consegnata (c)
- se gfsdn ha successo, riavviare da capo il monitor, e rieseguire la run (d)

2) controllare se è possibile collegarsi ai 2 server

- provare ad eseguire il login a Timoteo tramite ssh. (e1)
- provare ad eseguire il login a Jimcorvo tramite ssh. (e2)
- se il login ha successo, passare a verifica 3), 
- altrimenti, contattare Pintus. Nel caso risolva l'errore, rieseguire la run (d), altrimenti avvisare stakeholders che la run non sarà consegnata (c) 

3) verificare se è in esecuzione il processo principale WRF su Timoteo e Jimcorvo (f)

- se il processo è in esecuzione correttamente, procedere a 4)
- altrimenti, ripetere la verifica dopo 10 minuti e nel caso siano sempre assenti, avvisare stakeholders che la run non sarà consegnata (c) 

4) controllare se i processi UPP stanno girando correttamente

- Controllo i log del servizio di post-processing (h)
- Se il servizio sta girando, procedere al punto 5, altrimenti riavviare il servizio di post-processing sulla 213 (i)

5) verificare che i processi UPP producano i file risultanti

- Controllare che il log contenga la dicitura  
INFO: OUT-UPP-DOWNLOAD-48-3-2021101300: DONE
per ognuna delle ore già elaborate.
- Se ok, procedere al punto 6, altrimenti riavviare il servizio di post-processing sulla 213 (i)

6) Verificare che i risultati siano uploadati sulla nostra macchina AWS (l), e che siano creati i file degli indici correttamente. Verificare che i file siano caricati anche su Dewetra (m).
Se i file non sono caricati su macchina AWS o su Dewetra, scrivere mail a Pintus e segnalare il problema.


a) su 213: 
per la run delle 0:00 - ls /var/local/gfs/2021/10/12/1800/daita
per la run delle 12:00 - ls /var/local/gfs/2021/10/12/0600/daita
(49 files grib da ~44M)



b) su 213, come user wrfprod: /usr/local/gfs/gfsdn2 daita 54


c) inviare mail a: 	
chiara.deluigi@arpa.piemonte.it
meteo.arpa@arpa.piemonte.it
daniele.gandini@arpa.piemonte.it
paolo.bertolotto@arpa.piemonte.it

d) su 213:
sudo systemctl restart wrfita
e poi: 
* per la run delle 0:00: /usr/local/wrfita/run-today-job.sh
* per la run delle 12:00: /usr/local/wrfita/run-today-job-12utc-deliv.sh

e) su 213, come user wrfprod: 
ssh -i ~/.ssh/id_rsa.wrfprod timoteo
ssh -i ~/.ssh/id_rsa.wrfprod jimcorvo


f) su g100: squeue -u a07cim00

g) su g100: bash scripts/setReservation.sh 

h) su 213: sudo journalctl -u wrfita-2021 -n 215 -f

i) su 213: sudo systemctl restart wrfita

l) su 213, come user wrfprod: 
```
per la run delle 0:00 sudo ssh -i ~wrfprod/.ssh/id_rsa.wrfprod wrfrepo@54.194.166.92 ls -lh /share/wrfda-ita/
per la run delle 12:00 sudo ssh -i ~wrfprod/.ssh/id_rsa.wrfprod wrfrepo@54.194.166.92 ls -lh /share/wrfda-ita-12/
49 files grib fra 14 e 16 Mb l'uno. 4 file indexN.txt, che devono contenere nomi file della dozzina N
```
m) 

