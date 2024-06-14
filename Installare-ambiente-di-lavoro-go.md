1) Installare GVM

[https://github.com/moovweb/gvm](Go Version Manager)

Se si usa bash, installare con: 

```
bash < <(curl -s -S -L https://raw.githubusercontent.com/moovweb/gvm/master/binscripts/gvm-installer)
```

2) Installare ultima versione di Go (attualmente 1.22.4)

```
gvm install go1.22.4 -B
gvm use go1.22.4 --default
```

verificare la versione installata con:

```
go version
```