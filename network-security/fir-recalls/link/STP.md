# Spanning Tree Protocol
| [Torna su](../README.md)|
|------------------------------|

A livello fisico la rete non è un albero ma è ciclica per tollerare guasti, ma così non deve essere a livello logico per evitare la creazione di loop. Lo **Spanning Tree Protocol** prevede che la rete diventi un albero (_Spanning Tree_) chiudendo (a livello logico) alcune porte. Le porte disattivate vengono messe in uno stato di "blocking" e non inoltrano il traffico dati, ma rimangono in ascolto per poter essere riattivate in caso di guasti sulla rete. 

## Parametri decisionali
Vengono assegnati in fase di configurazione della rete:
- **Bridge Identifier**: identifica lo switch. Lo switch attivo con l'indetificatore più basso è il root.
- **Port Identifier**: identificatore univoco di ogni porta di uno switch.

## Algoritmo
1. Ad ogni switch si assegna un ID. Lo switch con ID più basso è il root. Il root sarà il nodo centrale per tutti i percorsi.
2. Si individua la porta di root (**Root port**) sugli altri switch, cioè quella che permette di raggiungere il root utilizzando il percorso più breve. Tale porta sarà l'unica ad inviare traffico verso il root.
3. Si individuano le porte designate (**Designated Ports**), cioè quelle porte che sono l'entry point unico di una sottorete. Lo switch responsabile di tale segmento di rete è detto **Designated Switch**.
4. Si chiudono tutte le altre, mettendole in stato di **Blocking**.

## Bridge Protocol Data Units (BPDU)
Messaggi scambiati dal protocollo.  Una BPDU contiene i campi: 
- **Root Identifier RI**: L'ID dello switch che si ritiene fosse il Root Bridge al momento dell'invio.
- **Root Path Cost RPC**: Il costo totale del percorso dal bridge che invia la BPDU fino al Root Bridge.
- **Bridge Identifier BI**: L'ID del bridge che sta inviando la BPDU.
- **Port Identifier PI**: L'ID della porta da cui viene inviata la BPDU

Quando arriva una BPDU spedita da A ad una porta R di LOCALE, viene fatto un confronto con i dati salvati e si applica il seguento algoritmo:
```
if RI(A) != RI(LOCALE) then
    if RI(A) < RI(LOCALE) then
        return BPDU(A)
    else
        return BPDU(LOCALE)
elseIf RPC(A) != RPC(LOCALE) then
    if RPC(A) < RPC(LOCALE) then
        return BPDU(A)
    else
        return  BPDU(LOCALE)
elseIf BI(A) != BI(LOCALE) then
    if BI(A) < BI(LOCALE)
        return BPDU(a)
    else
        return BPDU(LOCALE)
else
    if PI(A) < PI(LOCALE)
        return BPDU(a)
    else
        return BPDU(LOCALE)
end
```
se viene preferito BDPU(A) si aggiornano i dati, altrimenti non si fa nulla.

## Regole
Regole porte:
- Stato Designated (D): trasmette BPDU con <BI = a, PI = p>
- Stato Root (R): riceve BPDU
- Stato Blocked (B): riceve BPDU

| Bridge/Porte | Stato D | Stato R | Stato B |
|-----------|-----------|-----------|-----------|
| **Root b** | Tutte le porte. Trasmettono tutte una BPDU con: <RI = b; **RPC = 0**; BI = b; PI = p> | _Nessuna_ | _Nessuna_ |
| **Non Root x** | Varie. Trasmette da ciascuna porta p una BPDU con: <RI = b; **RPC = y + c**, BI = x; PI = p> dove c è il costo della rete connessa alla porta in stato R | Una. Riceve varie BDPU ne seleziona una sola con con <RI = b, RPC = y> | Varie |


---
Fonti:
- Slides e lezioni del corso "Fondamenti di Internet e Reti"
