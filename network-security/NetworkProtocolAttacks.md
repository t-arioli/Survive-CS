# Attacchi in rete
| [Torna su](/network-security)|
|------------------------------|
> **Prerequisiti**
>
> Fondamenti di Internet e Reti, [qui un po' di richiami per ripassare](./fir-recalls/README.md)

## Denial of Service (DoS) 
Tutto quell'insieme di attacchi in rete che hanno l'obiettivo di rendere un servizio non disponibile agli utenti legittimi. 

### Killer Packets
Invio di pacchetti malformati o anomali usati per far crashare o mettere fuori servizio una macchina.

> Vedi sezione [Datagrammi IPv4](./fir-recalls/network/IPDatagram.md)

- **Ping of Death**:
  > Vedi sezione [ICMP](./fir-recalls/network/ICMP.md)

  Attacco che sfruttava il fatto che il campo **Total Length** di un datagramma IPv4 definisse come limite di dimensione 65535 Bytes. Inviando u ICMP Echo di dimensionie superiore a questo limite (via Ping), questo pacchetto veniva frammentato in più pacchetti IPv4. L'host target (nei vecchi OS) ricostruiva il pacchetto ICMP originale solo alla ricezione di tutti i datagrammi IPv4 che lo avevano frammentato, causando però un buffer overflow date le dimensioni della echo request.
- **Teardrop**: venivano inviati pacchetti molto grandi, dunque frammentati, ma con **Fragmentation offset sovrapposti**: molti host non riuscendo a ricostruire il pacchetto originale crashavano.
- **Land Attack**:
  > Vedi sezione [sulla connessione TCP](./fir-recalls/transport/3WayHandshake.md)
  
  Sempre in vecchie versioni degli OS, mandando un pacchetto SYN con **Source IP = Destination IP**, la vittima cercava di aprire una connessione verso se stessa creando un loop nello stack TCP.

### SYN Flood
> Vedi sezione [sulla connessione TCP](./fir-recalls/transport/3WayHandshake.md)

Attacco in cui l'attaccante genera un gran volume di messaggi SYN da un indirizzo IP spoofed (potrebbe esserci un Firewall se usasse un indirizzo IP qualsiasi) ma senza mai completare la connessione, quindi senza mai inviare un SYNACK: lo scopo è causa un **blocco della Server Queue**, impedendo così la possibilità di stabilire connessioni con utenti legittimi e bloccando il servizio.

<img width=500 src="/.media/npa1.png" />

**Soluzione**: usando i **SYN Cookies**, il server non salva nulla in memoria alla ricezione di un SYN, ma compila un Cookie (inserito come Sequence Number del SYN-ACK) contenente le informazioni del richiedente la connessione, hashandole con un timestamp incrementale (un contatore che aumenta ogni 64 secondi) e altre informazioni. L'utente legittimo risponderà con un ACK contenente il (Sequence Number + 1), ma il Seq. Number è il Cookie stesso: alla ricezione il server recupererà il Cookie (ACK -1, che non ha salvato), verificherà ricomputandolo con gli stessi campi (provando anche con degli intervalli recenti al timestamp per tollerare latenze nella generazione del SYNACK inviato precedentemente) e, se trova un valore identico al Cookie ricevuto, salva la connessione in quanto valida.

### Distributed Denial of Service (DDoS)
Attacco DoS ma effettuato da un insieme di host malevoli detti **Bot** (che insieme compongono una rete detta **Botnet**) quindi da IP diversi, rendendo difficile la difesa. L'infrastruttura che governa la Botnet è detta **C&C**.

### Amplification
- **Smurf**

## Sniffing

## Spoofing

---
Fonti:
- Slides e lezioni del corso
- Kenney: ["Ping of Death"](https://insecure.org/sploits/ping-o-death.html)
- ["SYN Cookies"](https://cr.yp.to/syncookies/idea)
