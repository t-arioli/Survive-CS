# Attacchi in rete
| [Torna su](/network-security/README.md)|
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

  Attacco che sfruttava il fatto che il campo **Total Length** di un datagramma IPv4 definisse come limite di dimensione 65535 Bytes. Inviando un ICMP Echo di dimensioni superiori a questo limite (via Ping), questo pacchetto veniva frammentato in più pacchetti IPv4. L'host target (nei vecchi OS) ricostruiva il pacchetto ICMP originale solo alla ricezione di _tutti_ i datagrammi IPv4 in cui era frammentato, causando però un buffer overflow date le dimensioni della Echo Request.
- **Teardrop**: venivano inviati pacchetti molto grandi, dunque frammentati, ma con **Fragmentation offset sovrapposti**: molti host non riuscendo a ricostruire il pacchetto originale crashavano.
- **Land Attack**:
  > Vedi sezione [sulla connessione TCP](./fir-recalls/transport/3WayHandshake.md)
  
  Sempre in vecchie versioni degli OS, mandando un pacchetto SYN con **Source IP = Destination IP**, la vittima cercava di aprire una connessione verso se stessa creando un loop nello stack TCP.

### SYN Flood
> Vedi sezione [sulla connessione TCP](./fir-recalls/transport/3WayHandshake.md)

Attacco in cui l'attaccante genera un gran volume di messaggi SYN da un indirizzo IP spoofed (potrebbe esserci un Firewall se l'attaccante usasse un indirizzo IP qualsiasi) ma senza mai completare la connessione, quindi senza mai inviare un ACK: lo scopo è causa un **blocco della Server Queue**, impedendo così la possibilità di stabilire connessioni con utenti legittimi e bloccando il servizio.

<img width=500 src="/.media/npa1.png" />

**Soluzione**: usando i **SYN Cookies**, il server non salva nulla in memoria alla ricezione di un SYN, ma compila un Cookie (inserito come Sequence Number del SYN-ACK) contenente le informazioni del richiedente la connessione, hashandole con un timestamp incrementale (un contatore che aumenta ogni 64 secondi) e altre informazioni. L'utente legittimo risponderà con un ACK contenente il (Sequence Number + 1), ma il Seq. Number è il Cookie stesso: alla ricezione il server recupererà il Cookie (ACK -1, che non ha salvato), verificherà ricomputandolo con gli stessi campi (provando anche con degli intervalli recenti al timestamp per tollerare latenze nella generazione del SYNACK inviato precedentemente) e, se trova un valore identico al Cookie ricevuto, salva la connessione in quanto valida.

## Distributed Denial of Service (DDoS)
Attacco DoS ma effettuato da un insieme di host malevoli detti **Bot** (che insieme compongono una rete detta **Botnet**) quindi da IP diversi, rendendo difficile la difesa. L'infrastruttura che governa la Botnet è detta **C&C**.

### Amplification
Sottocategoria di attacchi DDoS in cui l'obiettivo rimane saturare la bandwidth della vittima ma sfruttando protocolli basati su UDP (quindi che non validano l'IP del mittente), in sintesi facendo scatenare da una singola richiesta migliaia di messaggi verso la vittima inviati dagli _amplifiers_, nodi che agiscono per conto dell'attaccante (triggerati dalla richiesta iniziale dell'attaccante). 

- **Smurf**:
  > Vedi sezione [ICMP](./fir-recalls/network/ICMP.md)

  L’attaccante invia un ICMP Echo Request a un indirizzo broadcast di una rete con come indirizzo sorgente l’IP spoofato della vittima. Tutti i dispositivi della rete risponderanno alla vittima (IP sorgente), amplificando il traffico con migliaia di ICMP replies.

  <img width=500 src="/.media/npa2.png" />

## Sniffing
Normalmente la NIC passa all'OS solo i pacchetti destinati all'indirizzo IP assegnato ad essa, ma è sempre possibile _sniffare_ tutti i pacchetti di rete letti direttamente dal livello 2.

## Spoofing
Tutto quell'insieme di attacchi in cui viene contraffatta un'identità.

### ARP Spoofing & Cache Poisoning

- **LAN generiche**:
  > Vedi sezione [ARP](./fir-recalls/link/ARP.md)

  Essendo ARP un protocollo stateless e senza autenticazione, basta inviare delle **ARP Replies** a _tutti_ i nodi in una sottorete per sovrascrivere i valori corretti nelle ARP tables e far si che il traffico verso un IP locale sia diretto verso il MAC address dell'attaccante. Infatti ARP si "fida" di qualsiasi messaggio ricevuto in LAN. Possibili soluzioni:
  - Verifica delle risposte ARP prima di accettarle, confrontando il MAC ricevuto con quello in cache, e agendo secondo policies stabilite in caso di conflitto.
  - Assegnare un SEQ/ID ad ogni ARP request (e ARP reply di conseguenza) evitando così di accettare ARP Replies fuori contesto.
- **CAM Tables MAC Flooding**: le CAM Tables sono l'analogo della ARP Table per gli Switch (ricorda che lavorano a livello 2) per instradare tutti i pacchetti nella LAN. Inviando molti pacchetti con MAC Addresses falsi si porta al riempimento della tabella (e al blocco dell'operatività dello switch). Possibili soluzioni:
  - Port security: limitare il numero di MAC Address che possono essere appresi da una singola porta.
- **Spanning Tree Protocol**:
  > Vedi sezione [STP](./fir-recalls/link/STP.md)

  I pacchetti BPDU non sono autenticati, quindi un attaccante può creare pacchetti falsi (inserendo il proprio MAC Address) per cambiare la topologia dello Spanning Tree e/o modificare il root, tanto non viene fatto alcun controllo e si prendono in considerazione tutti quelli che arrivano.
  
### TCP Spoofing Attack
> Vedi sezione [sulla connessione TCP](./fir-recalls/transport/3WayHandshake.md)

Cambiare l'IP sorgente nei pacchetti UDP e ICMP è semplice. Se l'attaccante si trova nella stessa rete, potrebbe poi sniffare le risposte dal server o usare un ARP Spoofing per catturarle (**non-blind spoofing**); se invece si trova in un'altra rete non riceverà tali risposte, le quali verrebbero comunque spedite all'IP che sta spoofando (**blind spoofing**).

- **Sequence Number Guessing (Attacco di Mitnick)**: per quanto riguarda TCP si aggiunge poi un altro ostacolo: l'handshake a 3 vie. TCP usa i Sequence Number e Acknowledgment Number per tracciare la connessione. Il Sequence Number iniziale (ISN) del server è scelto in maniera casuale ma, se si potesse prevedere, si potrebbe completare la connessione inviando un pacchetto ACK. A questo punto rimarebbe un ulteriore problema: l'attaccante sta comunque usando un IP spoofato, di conseguenza l'host legittimo con quell'IP riceverà quel pacchetto SYNACK dal server e, probabilmente, risponderà con un RST in quanto non ha avviato lui la connessione (ma appunto l'attaccante che sta "spoofando" il suo IP).

  L'attacco quindi deve avvenire su due fronti:
  - attaccare l'host "spoofato", in modo che non si accorga che sta venendo stabilita una connessione "a suo nome", usando un attacco DoS o DDoS. Non riceverà quindi il pacchetto SYNACK.
  - inviare un SYN con l'IP spoofato, e (parte più importante) **indovinare l'ISN del server**, inviando un pacchetto ACK con campi ACK = (server_ISN + 1) e SEQ = (client_ISN + 1). In passato, gli ISN erano semplicemente incrementali e dunque facili da indovinare.
    
  Completato l'handshake è possibile inviare comandi al server, non importa se l'attaccante non riceverà mai le risposte (che comunque saranno sempre indirizzate all'host sotto attacco DoS): l'obiettivo è _modificare alla cieca_ il comportamento del server fornendo comandi che ne cambino la configurazione (per esempio con RemoteSHell). L'IP spoofato quindi non deve essere uno qualsiasi ma un indirizzo di fiducia per il server, cioè con i permessi per aprire tale connessione (rsh). 

- **TCP Session Hijacking**: in questo attacco l'attaccante, trovandosi nella stessa LAN della vittima, si prende il controllo di una sessione già stabilita verso un server sfruttando ARP Spoofing e/o Sniffing (**non-blind spoofing**). Osservando la sequenza dei vari (Sequence Number, Acknowledgment Number) da entrambi i lati, procede a fingersi la vittima mettendola fuori gioco con un attacco DoS e continuando lo scambio di pacchetti "spoofando" il suo IP e modificando (Sequence Number, Acknowledgment Number) in modo che continuino senza che il server noti anomalie.
  
## MITM (Man-in-the-Middle)
L’attaccante si interpone fra due host e vede/modifica il traffico in tempo reale, instradando il traffico verso di se.
> Tutti gli attacchi visti prima possono rientrare in questa categoria se appunto c'è l'interposizione dell'attaccante, ma non è un classificazione rigida.

### DNS Cache Poisoning Attack (Attacco di Kaminsky)
> Vedi sezione [DNS](./fir-recalls/application/DNS.md)

1. L'attaccante fa una query ricorsiva al DNS Server locale (non authoritative) chiedendo di risolvere un dominio.
2. Il DNS Server locale contatta il DNS Authoritative Server
3. L'attaccante si finge quest'ultimo, spoofando il **DNS Query ID** (il transaction id di ogni DNS Request/Reply), e inietta un IP malevolo nella DNS Cache usando una risposta falsa.
4. Il record viene salvato e il sito malevolo verrà indirizzato dal dominio iniziale.

La parte complessa è spoofare il DNS Query ID, ma una volta non erano randomizzati, bensì incrementali.

### DHCP Poisoning Attack
> Vedi sezione [DHCP](./fir-recalls/network/DHCP.md)

L'attaccante intercetta la DHCP Request e risponde per primo, in modo che il client che tenta di connettersi imposti IP, Default Gateway e DNS Server malevoli.

### ICMP Redirect Attack
> Vedi sezione [ICMP](./fir-recalls/network/ICMP.md)

L'attaccante prepara un falso pacchetto ICMP Redirect per reindirizzare il traffico su una rotta precisa o addirittura verso un endpoint malevolo. ICMP include solo i primi 8 byte del pacchetto di risposta, quindi l'attaccante deve intercettare un pacchetto dalla vittima (ponendosi in una situazione MITM) per poter creare una ICMP Reply che contenga un vero header.

---
Fonti:
- Slides e lezioni del corso
- Gollmann: "Computer Security", cap. 17.1 e 17.2
- Kenney: ["Ping of Death"](https://insecure.org/sploits/ping-o-death.html)
- Bernstein: ["SYN Cookies"](https://cr.yp.to/syncookies/idea)
- Rossow: ["Amplification Hell: Abusing Network Protocols for DDoS"](https://www.christian-rossow.de/articles/Amplification_DDoS.php)
