# I Moduli

Un modulo è molto simile ad una [libreria](https://it.wikipedia.org/wiki/Libreria_(software)): viene caricato tramite la funzione *require* e possiede un nome globale contenente una tabella.

Un modulo può contenere una serie di funzioni e variabili, che sono racchiuse nella tabella che funge da [namespace](https://it.wikipedia.org/wiki/Namespace).

## Caricare un modulo

Dato un modulo contenuto in un file chiamato *nameUtils.lua*, contenente il seguente codice:

    local nameUtils = {}

    function nameUtils.GetFullName(name, surname)
        return name .. " " .. surname
    end

    return nameUtils

E' possibile chiamarlo dal programma (ad esempio in *main.lua*) in questo modo:

    nameUtilsModule = require("nameUtils")
    local fullname = nameUtilsModule.GetFullName("Marco", "Secchi")

> Il nome del modulo e quello del file devono essere uguali

> L'esempio sopra descritto parte dal presupposto che il file *nameUtils.lua* sia nella stessa cartella del file che lo chiama
