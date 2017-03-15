# Variabili
Una variabile è un insieme di dati in memoria che il programma può modificare.

Lua è un linguaggio tipizzato dinamicamente (*dynamically typed language*): questo significa che le variabili non hanno un *tipo* (i valori sì).

## Ambiente Locale e Globale

In Lua, a seconda del loro ambito (*scope*), le variabili possono essere:

* **Globali**: a meno che non sia definita *local* una variabile è sempre globale
* **Locali**: l'accesso di una variabile definita *local* è limitato allo *scope* in cui si trova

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

[Esempio su Repl.it](https://repl.it/GWai/2)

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

In Lua, esiste una funzione chiamata *type* che permette di conoscere il tipo di un valore. Ad esempio:

    print(type(10))

produrrà

    number

