A causa di un malfunzionamento di gennaio 2024 su galileo, attualmente le directory all'interno di $WORK/ol NON devono essere cancellate, perché gli script della run non le ricreano MAI.

In particolare, lo script di cancellazione delle directory non deve essere ripristinato

Da mia mail del 15/3 ad Antonio, Massimo, Lanucara:

Ciao, abbiamo consegnato tutto, ed ho aggiornato a mano i file index sulla macchina AWS.

Ho ricontrollato gli script per scrupolo, mi sembrano tutti a posto. Faccio un riepilogo cosí rimane tutto piú chiaro a tutti: 

- Lo script di cancellazione alle 12 é di nuovo disabilitato, quindi non rimuove le directory
- Le sottodirectory di $WORK/ol NON devono essere MAI cancellate a mano
- Lo script $WORK/scripts/clean.sh si occupa di rimuovere solo i files dentro $WORK/ol, prima dell'esecuzione della run giornaliera
- Le righe commentate dentro $WORK/scripts/clean.sh sono il vecchio 
metodo che cancellava anche le directory. Andranno ripristinate se e quando in futuro decideremo di togliere questa pezza.


ciao

Andrea