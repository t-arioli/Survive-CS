# Architetture delle reti sicure
| [Torna su](/network-security/README.md)|
|------------------------------|

## Firewalls
> Vedi sezione [Firewall](./secure-net-archs/Firewall.md)

## Architetture Dual/Multi Zone
Non vogliamo mischiare server che devono rimanere accessibili dall'esterno e componenti interne che devono rimanere private. La soluzione quindi è "dividere" la rete in base ai privilegi d'accesso, regolando il traffico usando dei firewalls. 

L'idea è creare quindi una zona semi pubblica detta DMZ (**DeMilitarized Zone**) dove hostare server pubblici, DNS local servers e server SMTP in ingresso. Nella DMZ non ci devono essere dati critici o non sostituibili, essendo quest'area da considerare rischiosa come la rete esterna.

<img width=500 src="/.media/dmz.png" />

Un esempio di regole sono le seguenti:

| Firewall | SRC IP | SRC PORT | Direzione del primo pacchetto | DST IP | DST PORT | Policy | Descrizione |
|-|-|-|-|-|-|-|-|
| FW1 | * | * | Qualsiasi | * | * | Deny | Default deny |
| FW1 | * | * | Da Internet a DMZ | Web server | 443 (HTTPS) | Allow | Il web server deve essere raggiungibile pubblicamente|
| FW1 | * | * | Da Internet a DMZ | Inbound mail server | 25 | Allow | Il server SMTP deve essere raggiungibile pubblicamente|
| FW2 | * | * | Qualsiasi | * | * | Deny | Default deny |
| FW2 | Inbound mail server | * | Da DMZ a Private Network 1 | IMAP Server | 587 | Allow | L'inbound mail server fa da relay per il traffico mail in ingresso |
| FW2 | Workstation | * | Da Private Network 1 a DMZ | * | 80, 443 | Allow | Permettere alla workstation di navigare (parte 1) |
| FW1 | Workstation | * | Da DMZ a Internet | * | 80, 443 | Allow | Permettere alla workstation di navigare (parte 2) |
| FW2 | Outbound mail server | * | Da Private Network 1 a DMZ | * | 25 | Allow | Permettere l'invio di mail in uscita (parte 1) |
| FW1 | Outbound mail server | * | Da DMZ a Internet | * | 25 | Allow | Permettere l'invio di mail in uscita (parte 2) |

## Virtual Private Networks
Permettere l'accesso alle risorse private (dai dipendenti) senza usare canali dedicati ma attraverso Internet, in maniera crittografata.

<img width=500 src="/.media/vpn.png" />

2 modalità:
- **Fully tunnelling**: ogni pacchetto va attraverso il tunnel. Singolo punto di controllo.
- **Split tunnelling**: il traffico solo verso la rete privata va nel tunnel, il traffico verso Internet passa attraverso l'ISP come al solito. Più efficiente, meno controllo.

Diverse tecnologie le implementano: **PPTP** (Point-to-point Tunneling Protocol) di Microsoft, **SSH Tunnel**, **OpenVPN** (basato su TLS), **IPSEC** su IPv6, ecc...

--- 
Fonti:
- Slides e lezioni del corso
- Gollmann: "Computer Security", cap. 17.3
