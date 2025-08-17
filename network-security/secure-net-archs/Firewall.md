# Firewall
| Parte della sezione su Architetture delle reti sicure |
|------------------------------|
| Questa pagina è un approfondimento della sezione [Architetture delle reti sicure](../SecureNetworkArchitectures.md). |

Un firewall è un sistema di controllo sugli accessi ad una rete che verifica tutti i pacchetti in entrata ed in uscita verso/da essa. Ha principalmente le funzionalità di filtro dei pacchetti IP e di NAT (Network Address Translation). Di fatto è la barriera tra la LAN e l'esterno. 

Un firewall verifica _tutto e solo_ il traffico che passa attraverso esso. È impotente nei confronti di attacchi provenienti dall'interno della rete o in presenza di percorsi incontrollati (es. un dispositivo in LAN che ha anche una connessione 5G attiva verso l'esterno). Solitamente è un dispostivo embedded con poco più di un firmware e qualche servizio, per avere una superficie d'attacco ridotta al minimo. 

Un firewall è semplicemente un applicatore di regole al più alto livello di sicurezza, definite di base come **"deny all, except..."**. Si classificano in base alla loro capacità di ispezionare i pacchetti per poter applicare tali regole.

## Network layer firewalls
Firewall a livello 3 e 4.

### Packet Filters


### Stateful Packet Filters (SPF)

## Application layer firewalls
Firewall a livello 4 e 5.

### Circuit Level Firewalls

### Application Proxies

---
Fonti:
- Slides e lezioni del corso
- Gollmann: "Computer Security", cap. 17.3
