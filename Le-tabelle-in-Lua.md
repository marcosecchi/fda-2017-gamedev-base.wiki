# Tabelle

Le tabelle in Lua permettono di creare i più disparati tipi di strutture, come array, liste, etc. Lua utilizza degli [array associativi](https://it.wikipedia.org/wiki/Array_associativo).

Una tabella non ha una lunghezza fissa e può crescere o diminuire in modo indefinito.

## Inizializzare una tabella

Per inizializzare una variabile come tabella, si utilizza la seguente sintassi:

    nome_tabella = {}

che crea una tabella vuota.

## Assegnare un valore ad un elemento di una tabella

Per assegnare un valore ad un elemento di una tabella si utilizza la seguente sintassi:

    nome_tabella[indice]= valore

L'indice può essere qualsiasi tipo di valore, eccetto *nil* e *NaN*.

Alternativamente, è possibile utilizzare questa notazione:

    nome_tabella.chiave = valore

che equivale a scrivere:

    nome_tabella["chiave"] = valore

## Manipolare le tabelle

Alcune funzioni, elencate di seguito, permettono di manipolare le tabelle:

* **table.concat (tabella [, separatore [, indice_inizio [,indice_fine]]])**: concatena le stringhe in una tabella secondo i parametri assegnati
* **table.insert (tabella [, posizione,] valore)**: inserisce un valore nella tabella alla posizione indicata
* **table.remove (tabella [, posizione])**: rimuove un elemento dalla tabella alla posizione indicata, ritornandone il valore
* **table.maxn (tabella)**: restituisce l'indice numerico più alto della tabella
* **table.sort (tabella [, comparatore])**: ordina la tabella, eventualmente utilizzando il comparatore opzionale
* **table.getn(tabella)**: restituisce il numero di elementi presenti nella tabella (cioè, la sua lunghezza)

> Nota: le parentesi quadre indicano dei valori opzionali

[Esempio su Repl.it](https://repl.it/GZVS/latest/162317)
