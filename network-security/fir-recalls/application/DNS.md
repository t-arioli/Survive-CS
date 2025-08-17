# Domain Names System
| [Torna su](../README.md)|
|------------------------------|

Il **DNS** è il servizio che permette di tradurre hostname in indirizzi IP. DNS è contemporaneamente:
- un database distribuito
- un protocollo applicativo client-server

È basato su UDP e riserva la porta 53.

## Funzionalità
- Traduzione degli hostname in indirizzi IP
- Host Aliasing: un hostname può avere più alias oltre all'hostname canonico. DNS può fornire tale CNAME dato un alias.
- Load Distribution: in caso di servizi replicati, fornisce tutte l'elenco dei CNAME + IP ma in ordine differente così da far ruptare gli hostname a cui saranno indirizzato il traffico.

 ## Struttura
 3 gerarchie di DNS Servers:
 - **Root server**: conserva i riferimenti ai server TLD per la risoluzione del dominio, sono i primi ad essere contattati.
 - **TLD (Top-Level Domain) server**: risolve i domini di primo livello e conserva i riferimenti per gli Authoritative servers.
  - (può esserci qualche DNS server intermedio)
 - **DNS Server Autoritativi**: risolve i nomi per una determinata organizzazione.

Inoltre esiste il **DNS Server locale**, primo punto di arrivo di una DNS request che si occupa di gestire l'interrogazione per conto dell'host ed inviarla al root server.

## Interrogazione
Il DNS Server locale si occupa di gestire la query. Questa può essere implementata in due modiç
- **query iterativa**: il DNS Server locale interroga ogni singolo DNS server, che si limitata fornire la risposta.
- **query ricorsiva**: ogni server si occupa di interrogare il server di livello inferiore, il DNS Server locale dialoga quindi solo con il Root Server.

## DNS Caching
Un DNS Server locale può cachare i record recuperati da una query e conservarli fino ad un timeout (in genere 2 giorni) in modo che se dovessero servire ad altri vengono forniti immediatamente invece di rifare tutta la query.

## Records
Ogni server contiene una tabella con i vari **resource records**, ognuno che rappresenta un'entità. In base al tipo di record si forniscono informazioni diverse.  

<img width=500 src="/.media/fir4.png" />


---
Fonti:
- Kurose, Ross: "Reti di calcolatori e Internet", cap. 2.4
- Tanenbaum, Van Steen: "Distributed Systems", cap. 5.3.4
- Slides e lezioni del corso
