# Operatori

Un operatore è un simbolo (formato da uno o più caratteri) che permette all'interprete Lua di intervenire a livello matematico o logico sui dati.

# Tipi di operatori

## Operatori aritmetici

Lua supporta i seguenti operatori aritmetici:

| Operatore 	| Descrizione      	|
|-----------	|------------------	|
| +         	| Addizione        	|
| -         	| Sottrazione      	|
| *         	| Moltiplicazione  	|
| /         	| Divisione        	|
| %         	| Modulo           	|
| ^         	| Esponenziale     	|
| -         	| Negazione unaria 	|

## Operatori relazionali

Lua permette di controllare la relazione tra due operatori nei seguenti modi:

| Operatore | Descrizione                                               |
|-----------|-----------------------------------------------------------|
| ==        | Controlla l'uguaglianza tra due operatori                 |
| ~=        | Controlla la disuguaglianza tra due operatori             |
| >         | Controlla se un operatore è maggiore di un altro          |
| <         | Controlla se un operatore è minore di un altro            |
| >=        | Controlla se un operatore è maggiore o uguale di un altro |
| <=        | Controlla se un operatore è minore o uguale di un altro   |

[Esempio su Repl.it](https://repl.it/GWwV/latest/162317)

## Operatori logici

Lua permette di effettuare le seguenti operazioni logiche tra operandi:

| Operatore | Descrizione                                          |
|-----------|------------------------------------------------------|
| and       | Ritorna 'true' se entrambi gli operandi sono 'true'  |
| or        | Ritorna 'true' se almeno uno degli operandi è 'true' |
| not       | Ritorna 'true' se l'operando è 'false' e viceversa   |

> E' possibile concatenare diverse operazioni logiche, eventualmente con l'aiuto delle parentesi per modificare la priorità di esecuzione.

## Operatori vari

| Operatore 	| Descrizione      	|
|-----------	|------------------	|
| ..         	| Concatenazione di stringhe|
| #         	| Lunghezza di una stringa o di una tabella|

# Precedenza

Gli operatori vengono eseguiti secondo il seguente schema:

    ^
    operatori unari (not   #     -     ~)
    *     /     //    %
    +     -
    ..
    <<    >>
    &
    ~
    |
    <     >     <=    >=    ~=    ==
    and
    or

E' possibile intervenire su questo ordine tramite l'utilizzo delle parentesi. Ad esempio:

    10 + 2 * 3 = 16
    (10 + 2) * 3 = 36