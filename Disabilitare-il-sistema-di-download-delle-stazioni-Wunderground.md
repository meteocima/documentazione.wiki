Collegarsi a timoteo, con questo comando aprire il crontab in edit:

```
sudo crontab -eu wrfprod
```

Ad oggi, il crontab dell'utente wrfprod é il seguente:

42 *     * * *   cd /var/local/wsdn2; /usr/local/bin/wsdn2 wund >> /var/log/wsdn.log 2>&1
00 3     * * *   cd /var/local/wsdneu; /usr/local/bin/wsdneu >> /var/log/wsdneu.log 2>&1
40 4    * * *   sh /usr/local/bin/archive.sh >> /var/log/wod.log 2>&1
54 11 * * * mount >> /tmp/userCron.txt

Per disabilitare il sistema di download delle stazioni Wunderground, cancellare o commentare queste 4 righe

