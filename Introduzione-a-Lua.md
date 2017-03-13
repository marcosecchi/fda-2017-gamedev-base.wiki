# Cos'è Lua?

> Lua is a powerful, efficient, lightweight, embeddable scripting language. It supports procedural programming, object-oriented programming, functional programming, data-driven programming, and data description.

*fonte: [lua.org](https://www.lua.org/about.html)*

Lua è stato creato nel 1993 da [Roberto Ierusalimschy, Luiz Henrique de Figueiredo e Waldemar Celes](https://www.lua.org/authors.html), membri del Tecgraf/PUC-RIO, il gruppo di Tecnologia em Computação Gráfica presso la [Pontificia Università Cattolica di Rio de Janeiro, in Brasile](http://www.puc-rio.br/index.html).

# Provare Lua

Per provare Lua, le principali possibilità sono:
* Installarlo sulla propria macchina
* Usare un editor online (ad esempio [repl.it](https://repl.it/languages/lua))

# Sintassi

## Stampare un messaggio alla console

    print("Messaggio di testo")

## Commentare il codice

    -- commento in una singola riga

    --[[ Commento
         su più
         righe ]]--

## Identificatori
Un *identificatore* in Lua è un nome utilizzato per definire una variabile, una funzione, oppure un qualsiasi altro elemento definito dall'utente. Un identificatore comincia con una lettera dalla *A* alla *Z*, dalla *a* alla *z* oppure un *underscore* '_', seguito da zero o più lettere, underscore e numeri (da *0* a *9*).

Lua è *case sensitive* (il che vuole dire che *pippo* è diverso da *Pippo*).

Alcuni esempi di identificatori:

    abc    a_123    posX    a123ca    _temp

## Parole riservate
Le parole elencate di seguito non possono essere utilizzate come identificatori, perché riservate:

    and
    break
    do
    else
    elseif
    end
    false
    for
    function
    if
    in
    local
    nil
    not
    or
    repeat
    return
    then
    true
    until
    while

# Variabili

## Tipi di Variabile

Una variabile è un insieme di dati in memoria che il programma può modificare. In Lua, esistono tre tipi di variabile, basati sullo *scope* (ambito):

* **Variabili Globali**: a meno che non sia definita *local* una variabile è sempre globale
* **Variabili Locali**: l'accesso di una variabile definita *local* è limitato allo *scope* in cui si trova
* **Table fields**: rappresentano uno speciale tipo di variabile che può contenere qualunque cosa, eccetto il valore *nil*

## Definire le Variabili

Una definizione di variabile può avere un tipo (opzionale) seguito da una lista di una o più variabili.

Alcuni esempi:

    a                           -- Variabile globale con valore nil
    local b                     -- Variabile locale con valore nil

## Dichiarare le Variabili
Le variabili possono essere inizializzate, assegnando loro un valore.

> *Nota*: Una variabile che non è inizializzata avrà valore *nil*.

Alcuni esempi:

    local c, d = 2, "A value"   -- Assegnazione di due variabili locali
    local e, f = 10             -- La variabile 'f' ha valore nil
    g = f                       -- Alla variabile 'g' è assegnato il valore della variabile 'f'

> *Nota*: Non è possibile assegnare un valore ad un altro valore.

Alcuni esempi:

    10 = 3                      -- Errore!
    "Marco" = "Antonio"         -- Errore!

# Tipi di Dati

| Tipo     	| Descrizione 	|
|----------	|-------------	|
| **nil**      	|Possiede un solo valore, *nil* la cui funzione è quella di essere differente da qualsiasi altro valore|
| **boolean**  	|Possiede due solo valori *true* o *false*|
| **number**   	|Può rappresentare valori interi o reali (floating points)|
| **string**   	|Rappresenta una sequenza di caratteri|
| **function** 	|Rappresenta un metodo scritto in *Lua* o *C*|
| **table**    	|Può contenere qualsiasi valore ed implementa array associativi (array che possono essere indicizzati da qualunque valore, eccetto *nil* e *NaN*)|
| **thread**   	|Viene utilizzato per l'esecuzione di coroutine|
| **userdata** 	|Permette di immagazzinare dati *C*|

## La Funzione *type*

In Lua, esiste una funzione chiamata *type* che permette di conoscere il tipo della variabile. Ad esempio:

    print(type(10))

produrrà

    number

