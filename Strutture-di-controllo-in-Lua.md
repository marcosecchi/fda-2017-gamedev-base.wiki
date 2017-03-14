# Le strutture di controllo

Una struttura di controllo permette di decidere se una parte di codice viene eseguita ed eventualmente quante volte.

Lua fornisce le seguenti strutture di controllo:
* **while/do/end**
* **repeat/until**
* **if/then/(elseif/then)/(else)/end**
* **for** (due versioni)

## Ciclo *while*

Un ciclo *while* prosegue fino a che una determinata condizione ha valore *true*: è quindi possibile che il codice non venga mai eseguito.

Sintassi:

    while(condizione) do
        blocco di codice da eseguire
    end

Quando la *condizione* diventa falsa, il programma passa direttamente al codice successivo ad *end*

## Ciclo *repeat/until*

Un ciclo *repeat/until* è simile al precedente (*while*), ma il controllo viene eseguito dopo che il blocco di codice è stato eseguito: il codice viene sempre eseguito almeno una volta.

Sintassi:

    repeat
        blocco di codice da eseguire
    until condizione

## Controllo *if*

TBD

## Ciclo For

Un ciclo *for* viene ripetuto un numero predefinito di volte

Sintassi:

    for *variabile*,*valore_finale* *valore*, *incremento* do
        *blocco di codice da eseguire*
    end

## Note

### Innestare un loop all'interno di un altro

I loop possono essere innestati uno all'interno dell'altro.

### Interrompere un loop

Un loop può essere interrotto tramite il comando *break*.

### Loop infinito

E' possibile creare un ciclo (volutamente o per errore) che prosegue in modo indefinito.

Ad esempio:

    while(true) do
      -- codice da eseguire
    end