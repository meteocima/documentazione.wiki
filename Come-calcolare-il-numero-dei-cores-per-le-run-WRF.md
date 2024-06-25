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

