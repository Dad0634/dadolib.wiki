# dadolib 
## Leggi Stringhe
si richiama con il comando leggi_str
per l'utilizzo di questo comando va definita una costante **"MAX" con il comando #define**. La costante va definita prima del comando **#include "dadolib.h"**. Questa  costante indicherà la lunghezza massima di ogni stringa presente all'interno del vettore. Il vettore che verrà passato alla funzione deve obbligatoriamente essere di lunghezza [MAX] 

La funzione deve essere richiamata in questo modo:

num = leggi_str(parole, max);

in cui:
* **num** sarà la variabile in cui verrà salvato il numero di caratteri che è stato inserito
* **parole** sarà il vettore di stringhe in cui salvare le stringhe inserite dall'utente
* **max** sarà il numero massimo di elementi inseribili nel vettore