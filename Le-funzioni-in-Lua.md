# Le funzioni

Una funzione permette di raggruppare, all'interno di un programma, una serie di istruzioni che risolvono operazioni più o meno complesse ricevendo una serie di valori in ingresso (*input*) e producendone in uscita (*output*).

Sintassi:

    nome_funzione = function(parametro_1, ..., parametro_n)
      -- corpo della funzione
      return valore_1, ..., valore_n  -- opzionale
    end

Che è equivalente a scrivere:

    function nome_funzione(parametro_1, ..., parametro_n)
      -- corpo della funzione
      return valore_1, ... valore_n  -- opzionale
    end

> una funzione può essere dichiarata *local* come qualsiasi altra variabile.

## Chiamare una funzione

Per poter eseguire il codice di una funzione, la si deve 'chiamare'.

    print("Messaggio di testo")    -- chiama la funzione print()

## Parametri di una funzione

Una funzione può avere zero o più parametri, che si comporteranno come variabili locali all'interno del blocco della funzione stessa.

[Esempio su Repl.it](https://repl.it/GYHW/latest/162317)

Non è necessario assegnare tutti i parametri dichiarati: quelli non assegnati avranno valore *nil*.

### Numero di parametri variabile

Esistono casi in cui non si conosce a priori il numero di parametri passati: in questi casi si utilizzano tre punti '...':

    function nome_funzione(...)
      -- codice della funzione
    end

[Esempio su Repl.it](https://repl.it/GYHn/latest/162317)