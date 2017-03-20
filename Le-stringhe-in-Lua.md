# Approfondimento sulle stringhe

Una stringa rappresenta una sequenza di caratteri. Una stringa può essere definita nei seguenti modi:

* Caratteri tra doppie virgolette *"..."*
* Caratteri tra singole virgolette *'...'*
* Caratteri tra doppie parentesi quadre *\[\[...\]\]*

Esempi:

    var1 = "Testo 1"
    var2 = 'Testo 2'
    var3 = [[Testo 3]]

## 'Escaping' dei caratteri speciali

Il carattere di *escape* '\\' permette di cambiare il comportamento normale di un carattere all'interno di una stringa.

Alcuni esempi:

    print("\"")  -- stampa le virgolette doppie
    print("prima riga\nseconda riga")  -- stampa il testo su due righe

## Manipolare le stringhe

Alcune funzioni permettono di manipolare il testo in una stringa. Di seguito sono riportati alcuni metodi forniti da Lua:

* **string.upper(stringa)**: il testo viene reso tutto maiuscolo
* **string.lower(stringa)**: il testo viene reso tutto minuscolo
* **string.gsub(stringa, stringa_da_cercare, stringa_da_sostituire)**: sostituisce tutte le occorrenze di un testo, con un altro testo
* **string.strfind(stringa, stringa_da_cercare)**: ritorna il punto di inizio e di fine della stringa cercata oppure *nil* se non trova niente
* **string.reverse(stringa)**: ritorna una stringa che è l'inverso di quella passata
* **string.len(stringa)**: ritorna il numero di caratteri della stringa
* **string.rep(stringa, n)**: ripete la stringa un numero *n* di volte
* **string.format(stringa, ...)**: formatta il testo di una stringa

[Esempio su Repl.it](https://repl.it/GWy4/latest/162317)

## Concatenare le stringhe
Come abbiamo [visto in precedenza](https://github.com/marcosecchi/fda-2017-gamedev-base/wiki/Gli-operatori-in-Lua#operatori-vari), è possibile concatenare due stringhe utilizzando i due punti *..*

    print(stringa1 .. stringa2)




