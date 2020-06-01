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