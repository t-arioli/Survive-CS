# Address Resolution Protocol
| [Torna su](../README.md)|
|------------------------------|

**ARP** è un protocollo per la traduzione degli indirizzi IP (locali) in indirizzi MAC e permettere così la comunicazione tra nodi a livello 2 in una sottorete. 

Ogni nodo possiede in RAM una tabella (**ARP Table**) che contiene le associazioni <IP>:<MAC> e permettere così la compilazione del frame ethernet che incapsuli il datagramma IP. Se manca l'associazione, ARP prevede che il nodi invii una ARP Request in broadcast (all'indirizzo MAC di broadcast, FF-FF-FF-FF-FF-FF) e si aspetta una ARP reply (in unicast) dal nodo che abbia quell'indirizzo IP locale configurato nella propria scheda di rete. In caso nessuna risponda singifica che quell'IP non è nella sottorete.

Nel caso di invii verso IP esterni, il MAC address deve essere quello della scheda di rete del router, quindi (se non ce l'ha) invia un ARP request in broadcast chiedendo il MAC del default gateway; il router risponderà e si procederà al salvataggio.

---
Fonti:
- Kurose, Ross: "Reti di calcolatori e Internet", cap. 6.4.1
