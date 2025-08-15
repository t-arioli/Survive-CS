# Dynamic Host Configuration Protocol
| [Torna su](../README.md)|
|------------------------------|

Protocollo per l'assegnazione automatica e dinamica (ogni volta lo stesso o ogni volta diverso, a scelta) degli IP a nuovi host che si connettono nella rete.

È un protocollo client-server, quindi nella rete deve esserci un **DHCP Server** oppure, nel caso di una sottorete, un **DHCP relay** (di fatto il router) che fa da gateway delle richieste verso il vero DHCP Server. 

Processo di assgenazione IP:
1. Appena l'host si collega alla rete (livello 2) invia un segmento UDP/IP (chiamato **DHCP Discover**) attraverso la porta 67 in broadcast, mettendo come IP Source 0.0.0.0
2. Il server DHCP risponde (in broadcast) con un messaggio detto **DHCP Offer** dalla porta 68, contenente l'ID della transazione, l'IP proposto, la subnet mask, la durata della concessione. 
3. Il cliente sceglierà (se ha ricevuto più DHCP Offer) e risponderà con una **DHCP Request** (in unicast, ora si sa quale è l'indirizzo del server) contenente i parametri di configurazione.
4. Il server risponde con **DHCP ACK**

5. **DHCP release**: il client rilasca l'IP (raro)

---
Fonti:
- Kurose, Ross: "Reti di calcolatori e Internet", cap. 4.3.3
- Slides e lezioni del corso
