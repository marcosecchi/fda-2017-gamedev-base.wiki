## La struttura di un videogioco in LÖVE

Quando si lancia un videogame realizzato in LÖVE, questo si preoccupa di lanciare una serie di funzioni (*callbacks*) che vengono ripetute secondo una logica ben precisa.

Una *callback* funziona al 'contrario' rispetto ad una funzione normale, nel senso che è il sistema che si preoccupa di chiamarla, e non chi scrive il codice.

Le principali funzioni di LÖVE sono:

* **love.load(arg)**:
* **love.update(dt)**:
* **love.draw()**: 

### Lifecycle

Durante l'esecuzione, le funzioni elencate sopra, vengono eseguite secondo le seguenti regole:

1. Viene chiamata *love.load(arg)*
1. Viene chiamata *love.update(dt)*
1. Viene chiamata *love.draw()*
1. Si torna al punto 2.

> Il ciclo si ripete all'infinito oppure fino a che il programma non viene interroto
