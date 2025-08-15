# Internet Control Message Protocol
| [Torna su](../README.md)|
|------------------------------|

**ICMP** è un protocollo per inviare informazioni di debug e errori a livello di rete tra host e router. Si usa di base per notificare errori e testare raggiungibilità. Non è parte di IP ma è un protocollo "sopra di esso" nonstante sia sempre a livello 3, quindi i messaggi ICMP vengono incapsulati dentro i datagrammi IPv4. 

I messaggi ICMP sono strutturati con un campo Tipo, uno Codice (, un checksum) e come dati la copia dell'header del datagram + i primi 8 byte cui si riferiscono (che ha scatenato l'invio dello stesso). I tipi di messaggi sono:
- Address Mask request/reply: inviato per ottenre la subnet mask / risposta del router
- Timestamp request/reply
- Source quench: router segnala ad host che sta generando congestione. Obsoleto
- Parameter problem: errore in un campo dell'header IP
- Echo request/reply: verifica/conferma raggiungibilità
- Time exceeded: TTL scaduto
- Redirect: indica un router migliore
- Destination unreachable: Host / porta / rete non raggiungibile

Programmi che usano ICMP:
- ping: usa Echo req/rep
- traceroute: usa Time exceeded e Destination unreachable (incrementa TTL inviando richieste ad una porta sicuramente chiusa per ricevere un altro messaggio ICMP di Destionation unreachable ma dall host target)

---
Fonti:
- Slides e lezioni del corso
- Kurose, Ross: "Reti di calcolatori e Internet", cap. 5.6
