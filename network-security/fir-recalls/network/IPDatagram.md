# Datagrammi IPv4
| [Torna su](../README.md)|
|------------------------------|

<img width=500 src="/.media/fir1.png" />

L'header va dal capo Versione (VER) al campo Opzioni (Option), siccome è variabile la lunghezza del singolo datagramma è salvata nel campo HLEN. Di default (senza opzioni) la lugnhezza dell'header è di 20B.

Il datagramma IPv4 ha dimensioni variabili, ma ancora più variabili sono le dimensioni del frame livello 2 che incapsula il datagramma: variano in base alla singola rete di passaggio, il protocollo livello 2 scelto e la MTU del frame. Quindi è probabile che il datagramma IPv4 debba essere frammentato in più datagrammi in modo che questi possano fisicamente starci dentro un frame. Per tenere il protocollo IPv4 semplice si è deciso di delegare il compito di riassemblare datagrammi frammentati in più frame ai nodi destinatari finali.

Per poter fare ciò si usano i flag:
- Identification: identifica datagrammi che in origine erano un unico e sono stati frammentati.
- Flags: contiene 1 bit che dice se è l'ultimo frammento di una serie (l'altro bit serve per dire se la frammentazione è consentita o no, il primo bit serve a delimitare proprio il campo Flags).
- Fragmentation Offset: indica l'offset del frammento nella ricostruzione.

---
Fonti:
- Kurose, Ross: "Reti di calcolatori e Internet", cap. 4.3.1 e 4.3.2
- Slides e lezioni del corso
