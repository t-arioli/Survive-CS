# Firewall
| Parte della sezione su Architetture delle reti sicure |
|------------------------------|
| Questa pagina è un approfondimento della sezione [Architetture delle reti sicure](../SecureNetworkArchitectures.md). |
> **Prerequisiti**
>
> Fondamenti di Internet e Reti

Un firewall è un sistema di controllo sugli accessi ad una rete che verifica tutti i pacchetti in entrata ed in uscita verso/da essa. Ha principalmente le funzionalità di filtro dei pacchetti IP e di NAT (Network Address Translation). Di fatto è la barriera tra la LAN e l'esterno. 

Un firewall verifica _tutto e solo_ il traffico che passa attraverso esso. È impotente nei confronti di attacchi provenienti dall'interno della rete o in presenza di percorsi incontrollati (es. un dispositivo in LAN che ha anche una connessione 5G attiva verso l'esterno). Solitamente è un dispostivo embedded con poco più di un firmware e qualche servizio, per avere una superficie d'attacco ridotta al minimo. 

Un firewall è semplicemente un applicatore di regole al più alto livello di sicurezza, definite di base come **"deny all, except..."**. Si classificano in base alla loro capacità di ispezionare i pacchetti per poter applicare tali regole.

Si dividono in:
- **Network layer firewalls**: firewall a livello 3 e 4:
  - Packet Filters (livello 3)
  - Stateful Packet Filters (livello 3 e 4)
- **Application layer firewalls**: firewall a livello 4 e 5:
  - Circuit Level Firewalls (livello 4 e 5)
  - Application Proxies (livello 5)

## Packet Filters
> Vedi sezione [Datagrammi IPv4](../fir-recalls/network/IPDatagram.md)

Processa pacchetto per pacchetto. Estrae l'header IP (e parte dell'header TCP)
- IP:Porta sorgente e IP:Porta destinazione
- Tipo di protocollo
- Opzioni IP

È stateless: non traccia le connessioni TCP e non ispeziona il payload (dati) del pacchetto.
> Vedi ACL di Cisco

Indipendentemente dalla specifica sintassi, le rules sono espresse come:
```
if (il pacchetto matcha una certa condizione) then
    block / allow / log /other PACKET;
end;
```

Esempi di comandi del firewall nativo in Linux:
- `iptables -P INPUT DROP`: `iptables` è il comando per definire una nuova policy, `-P` è l'opzione per dire "policy di default" quindi applicala se nessuna delle regole successive viene rispettata, `INPUT DROP` è "droppa tutti i pacchetti in input". È la **default deny**.
- `iptables -A INPUT -d 10.0.0.1 -j ALLOW`: `-A INPUT` è l'opzione per dire "Appendi una nuova regola per i pacchetti in input", `-d 10.0.0.1` indica "tutti i pacchetti destinati a 10.0.0.1", `-j ALLOW` indica che l'azione da eseguire se le condizioni sono rispettate è "allow".
- `iptables -P OUTPUT DROP`: default deny per il traffico in output.
- `iptables -A OUTPUT --dport 25 -j ALLOW`: `--dport 25` permette il traffico TCP/UDP verso la porta 25, quindi questa regola permette il traffico in uscita solo per il protocollo SMTP.

Essendo stateless non permette di distinguere spoofed IPs.

## Stateful Packet Filters (SPF)
Come sopra + tiene traccia della connessione TCP e a che punto si trova. Rende così più sicura la regola di deny:
- Nel firewall stateless, le regole devono consentire il traffico in entrata e in uscita in modo esplicito, rendendo la "deny rule" meno sicura: non si crea un "passaggio", bensì due unidirezionali.
- Nel firewall stateful, le regole negano tutto il traffico in entrata non richiesto, ma il firewall permette comunque il traffico di risposta legittimo riconoscendo una sessione stabilita dall'interno ("_Only responses are allowed_"). Rimane definito quindi "un passaggio solo".

Essendo per fatta una **verifica sulle connessioni** e non sui pacchetti, il numero di connessioni aperte simultaneamente influenza la performance (anche se ciascuna magari sta scambiando pochi pacchetti), ma dall'altra parte permette il **Tracking** (su cui fare Logging e Accounting), **ispezione profonda sui contenuti** e sui protocolli all'interno dei pacchetti (DPI), implementare il **NAT** e **deframmentare** + ricostruire i pacchetti (prevenendo attacchi come [Teardrop](../NetworkProtocolAttacks.md#killer-packets)): la memoria è gestita proprio per evitare il crash causato da attacchi, ricostruendo il pacchetto in modo sicuro e man mano che arriva, scartandolo subito non appena rileva anomalie nell'offset o nelle dimensioni.

### Network Address Translation
> **Sessione**: connessione persistente e atomica tra due host a livello 4
>
La sessione è un concetto legato al protocollo TCP, mentre in UDP non esiste questo concetto, nonostante nelle applicazioni che si appoggiano su di esso (VoIP, DNS, Streaming) possiamo identificare un concetto di _sessione logica_.

Nell'implementazione del NAT la parte più delicata è capire come permettere lo stabilire di una sessione nel momento in cui gli IP intranet vengono tradotti nell'unico esterno. Infatti il rischio è di non riuscire a mantenere la sessione stabilita e/o di non riuscire ad indentificarla correttamente nello scambio di pacchetti successivo.

- **TCP**:
  
  <img width=500 src="/.media/firewall1.png" />
  
  1. Dall'interno viene inviato un pacchetto SYN. Attraverso il firewalll viene verificato se lo slot NAT esiste. Se non esiste (come molto probabile se si tratta di un pacchetto SYN) si controllano le regole e, se la connessione è permessa, si crea un nuovo slot NAT
  2. La risposta SYNACK arriva dall'esterno, di nuovo viene fatto un check se esiste lo slot NAT (se è tutto ok la risposta è sì). Se non dovesse esistere il pacchetto viene scartato.

  > Nello schema si vede come vengano modificati anche i campi ISN e ACK dei pacchetti attraverso il NAT. Ho verificato sul libro Kurose, Ross: "Reti di calcolatori e Internet", cap. 4.3.4 e non ci cita mai questa cosa. A quanto pare è possibile per
  > 1. motivi di sicurezza
  > 2. nel caso vengano modificati valori all'interno del payload TCP dunque portando ad avere pacchetti con più byte e quindi potenzialmente più pacchetti proprio. Ma io credo sia più la prima cosa in questo caso perché modifica con un offset fisso.

- **UDP**:
  
  <img width=500 src="/.media/firewall2.png" />
  
  Viene gestita in maniera simile a prima ma invece di controllare ISN e ACK per capire a quale sessione appartiene (campi non presenti nell'header UDP) si controlla se all'interno di un certo timeout (ad esempio 2 minuti) ci sono stati invii sempre tra src e dst.

### File Transfer Protocol
FTP è l'esempio di protocollo che usa porte dinamiche: sulla porta 21 stabilisce il cosiddetto **Control channel** (la connessione su cui vengono inviati i comandi) mentre le porte su cui avverrà lo scambio dei dati sono decise a runtime (**Data channel**). FTP in modalità standard opera come segue:
1. Il client invia al Server (<indirizzo server>:<porta 21>) il comando `PORT <indirizzo client>:<DYNAMIC>` dove <DYNAMIC> è la sua porta verso cui il server deve aprire il Data channel.
2. Il server risponde con OK
3. Il server apre una connessione dalla sua porta (20) verso <ip client>:<DYNAMIC>

<img width=500 src="/.media/firewall3.png" />

Il firewall del client deve permettere quindi l'apertura della connessione verso il client per il data channel. Inoltre il NAT non esporrà l'indirizzo+porta del client ma la sua traduzione pubblica, quindi il firewall deve poter leggere il contenuto del payload a livello 5 e modificarne il contenuto. Analogo discorso va fatto lato server. In sintesi:
- il firewall lato cliente deve aprire una connessione **outbound** (verso l'esterno) sul client verso la porta :21 del server + dinamicamente aprire e chiudere connessioni **inbound** (verso l'interno) sulla porta :DYNAMIC del client specificata nel comando PORT.
- il firewall lato server deve aprire una connessione **inbound** (verso l'interno) sulla porta :21 del server + dinamicamente aprire e chiudere connessioni **outbound** (verso l'esterno) sul server verso la porta :DYNAMIC del client specificata nel comando ricevuto PORT.

<img width=500 src="/.media/firewall4.png" />

FTP può essere eseguito anche in modalità passiva, dove cioè è sempre il client ad aprire le connessioni verso il server, anche per il Data channel. Ciò lo rende più facile da gestire a livello di firewall:
1. Il client invia al Server (<indirizzo server>:<porta 21>) il comando `PASV`
2. Il server risponde con OK <DYNAMIC>, indicando quindi la sua porta verso cui aprire la connessione per il trasferimento di dati.
3. Il client apre una connessione dalla sua porta verso <IP server>:<DYNAMIC> 

In sintesi:
- il firewall lato client deve aprire una connessione **outbound** (verso l'esterno) sul client verso la porta :21 del server + dinamicamente aprire e chiudere connessioni **outbound** (verso l'esterno) sul client verso la porta :DYNAMIC sempre del server.
- il firewall lato server deve aprire una connessione **inbound** (verso l'interno) sulla porta :21 del server + dinamicamente aprire e chiudere connessioni **inbound** (verso l'interno) sulla porta :DYNAMIC sempre del server.

<img width=500 src="/.media/firewall5.png" />
  
## Circuit Level Firewalls
Il client si connette ad una porta TCP specifica del firewall, che lo connette a <indirizzo ip>:<port> desiderata. Di fatto un proxy TCP. Non usato

## Application Proxies
Come i Circuit Firewalls ma a livello 5. Mai trasparenti al client, ogni protocollo richiede il proprio proxy per ispezionare, validare e modificare dati a livello applicativo. Permette così di autenticare utenti, applicare policies di filtering, scanning, antispam, logging avanzato, ecc.

Può essere usato per difendere i client o per difendere i server (reverse proxy).

---
Fonti:
- Slides e lezioni del corso
- Gollmann: "Computer Security", cap. 17.3
