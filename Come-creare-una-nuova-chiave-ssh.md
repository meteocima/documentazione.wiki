# Come cambiare la chiave SSH usata da wrfm sulla 213 per la connessione a Galileo

1) Aprire il file di configurazione di wrf monitor:

```bash
sudo vi /usr/local/wrfm/wrfm.toml
```

2) La configurazione di Galileo si trova nella sezione del file [ssh.galileo]. In quella sezione, modificare la proprietà `key = ` impostandola al nome della nuova chiave. Impostare la proprietà a `key = /root/.ssh/id_rsa.galileo.2020`. Salvare e chiudere il file.

3) Generare una nuova chiave SSH:
```
sudo ssh-keygen -f /root/.ssh/id_rsa.galileo.2020 -t rsa -b 4096 
```
Al prompt, dare una passphrase vuota.

4) Verificare che i due file `id_rsa.galileo.2020` e `id_rsa.galileo.2020.pub`
```bash
andrea.parodi@drihm:~$ sudo ls /root/.ssh/
authorized_keys		 id_rsa.parodiproject	   id_rsa.wrfprod
id_rsa			 id_rsa.parodiproject.pub  id_rsa.wrfprod.pub
id_rsa.galileo		 id_rsa.pub		   known_hosts
id_rsa.galileo.2020	 id_rsa.pub.parodiproject  known_hosts.old
id_rsa.galileo.2020.pub  id_rsa_wrfprod
andrea.parodi@drihm:~$
```

5) Collegarsi a Galileo con la vecchia chiave o con la password, e aprire il file `authorized_keys`
``` bash
vi ~/.ssh/.ssh/authorized_keys
```
Inserire, alla fine di questo file, tutte le righe del file `id_rsa.galileo.2020.pub`, senza nessuna riga di separazione con il precedente contenuto. Questo file può essere trasmesso con qualsiasi mezzo perchè è la parte "pubblica" della coppia di chiavi. Il file `id_rsa.galileo.2020` è la parte privata, e dovrebbe essere trasmessa, solo se necessario, tramite canali sicuri.



6) collegarsi a dumbo ed installare la stessa chiave anche lì.
 
7) modificare lo script /root/wps19.sh in modo che utilizzi la chiave appena installata.
 