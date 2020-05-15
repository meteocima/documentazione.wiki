# Come cambiare la chiave SSH usata da wrfm sulla 213 per la connessione a Galileo

1) Aprire il file di configurazione di wrf monitor:

```bash
sudo vi /usr/local/wrfm/wrfm.toml
```

2) La configurazione di Galileo si trova nella sezione del file [ssh.galileo]. In quella sezione, modificare la proprietà `key = ` impostandola al nome della nuova chiave. Impostare la proprietà a `key = /root/.ssh/id_rsa.galileo.2020`. Salvare e chiudere il file.

3) Generare una nuova chiave SSH:
 * https://www.ssh.com/ssh/keygen/
 * 