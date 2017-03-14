# Sintassi

Lua è un linguaggio di tipo libero (*free-form*): ignora gli spazi, gli a capo ed i commenti tra i vari elementi lessicali, escluso il caso in cui vengono utilizzati come delimitatori.

Lua è *case-sensitive*: *albero* è diverso da *Albero* che è diverso da *alBero*.

## Stampare un messaggio alla console

    print("Messaggio di testo")

## Commentare il codice

    -- commento in una singola riga

    --[[ Commento
         su più
         righe ]]--

[Esempio su Repl.it](https://repl.it/GUFt/1)

## Identificatori
Un *identificatore* (o nome) in Lua è un nome utilizzato per definire una variabile, una funzione, oppure un qualsiasi altro elemento definito dall'utente. Un identificatore comincia con una lettera dalla *A* alla *Z*, dalla *a* alla *z* oppure un *underscore* '_', seguito da zero o più lettere, underscore e numeri (da *0* a *9*).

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

## Whitespace

*Whitespace* è un termine che, in Lua (ma anche in altri linguaggi), indica spazi, tabulature, a capo e commenti.

Un *whitespace* permette all'interprete Lua di riconoscere un elemento nel codice da un altro. Ad esempio:

    local name

è differente da:

    localname

In alcuni casi, non è necessario inserire un *whitespace* (se non per un motivo di leggibilità):

    sum = num1 + num2

è identico a:

    sum=num1+num2

> Una linea che contiene solamente *whitespace* viene totalmente ignorata dall'interprete Lua.
