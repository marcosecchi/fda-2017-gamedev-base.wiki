## La struttura di un videogioco in LÖVE

Un programma creato in LÖVE deve necessariamente contenere un file chiamato *main.lua* ed un altro, opzionale, chiamato *conf.lua*: il primo serve da "punto di ingresso" per il programma, mentre il secondo viene utilizzato per configurare alcuni elementi, come le dimensioni della finestra, etc.

Quando si lancia un videogame realizzato in LÖVE, questo si preoccupa di lanciare una serie di funzioni (*callbacks*) che vengono ripetute secondo una logica ben precisa.

Una *callback* funziona al 'contrario' rispetto ad una funzione normale, nel senso che è il sistema che si preoccupa di chiamarla, e non chi scrive il codice.

Le principali funzioni di LÖVE sono:

* **love.load(arg)**
* **love.update(dt)**
* **love.draw()**

### love.load(arg)

La funzione *love.load* viene utilizzata per inizializzare l'applicazione, ad esempio assegnando alcuni valori globali o caricando elementi di configurazione (mappe, etc.). 

### love.update(dt)

La funzione *love.update* viene utilizzare per calcolare la logica del programma, e viene lanciata una volta per frame.

### love.draw()

La funzione *love.draw* viene utilizzare per "disegnare" sullo schermo gli elementi di gioco, e viene lanciata una volta per frame.

## Lifecycle

Durante l'esecuzione, le funzioni elencate sopra, vengono eseguite secondo le seguenti regole:

1. Viene chiamata *love.load(arg)*
1. Viene chiamata *love.update(dt)*
1. Viene chiamata *love.draw()*
1. Si torna al punto 2.

> Il ciclo si ripete all'infinito oppure fino a che il programma non viene interroto.

> I punti 2. e 3. vengono eseguiti ad ogni frame visualizzato a schermo

## Il file *conf.lua*

come accennato in precedenza, il file *conf.lua* viene utilizzato per inizializzare alcuni elementi del programma, come le dimensioni dello schermo.
Deve contenere una singola funzione di callback, chiamata *love.conf*, che viene chiamata prima che il programma vero e proprio venga eseguito.

Per un elenco completo dei parametri disponibili, si rimanda alla [documentazione ufficiale](https://love2d.org/wiki/Config_Files).