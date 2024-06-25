## cores

Per calcolare il parallelismo massimo in cores utilizzabile nelle run WRF, é necessario:

1) prendere il dominio con la risoluzione piú piccola, (in punti), sia in orizzontale che in verticale (potrebbe non essere lo stesso dominio)
2) dividere per 10 la risoluzione trovata orizzontale e verticale, e moltiplicare fra loro questi numeri
3) il numero ottenuto é il numero massimo di cores che si possono usare per le run.

WRF cerca automaticamente di scomporre il numero di cores con cui in gira in X x Y ideali. Non sempre riesce, in questi casi é possibile forzarlo usando le due variabili nproc_y ed nproc_x nella namelist.



## quilting 

La regola generale sul quilting invece é 


`<numero di files prodotti per ogni ora> x <numero di nodi di calcolo usati> = <numero di cores usati per il quilting>`

quindi supponendo che io produca ogni ora 3 file x 22 nodi

avremo 3 file x 22 nodi = 66 cores

Questi dati vanno inseriti nella namelist cosí:

&namelist_quilt
    nio_tasks_per_group      = 22,
    nio_groups               = 3,
/


Comunque nel tempo ho notato che la formula non produce
sempre i risultati migliori: bisogna provare, ed a volte é piú
conveniente non usare affatto il quilting.

