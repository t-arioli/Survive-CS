# Stabilire connessione TCP
| [Torna su](../README.md)|
|------------------------------|

## Segmento TCP
Struttura del segmento TCP (pacchetto). Il campo Control è composto da 6 bit: URG, ACK, PSH, RST, SYN e FIN.

<img width=500 src="/.media/fir2.png" />

## Handshake a 3 vie 
L'host A vuole stabilire una connessione verso l'host B:
1. Invia un segmento TCP che non contiene dati, ma è solo un header con il bit **SYN=1** (infatti in pratica questo segmento viene chiamato _SYN_). A sceglie un numero casuale e lo mette all'interno del campo **Sequence Number**. Invia il segmento dentro un datagramma IP a B.
2. B riceve il datagramma IP, estrae il segmento SYN e aggiunge nella coda **Server Queue** una entry contenente <IP A, porta, Sequence Number, timeout>. Questa è la coda delle richieste pendenti. Genera poi un segmento TCP con SYN=1, nessun dato, il campo (**Acknowledgment Number**) ACK= (Sequence Number ricevuto da A +1) e come Sequence Number un numero casuale generato. Questo segmento viene chiamato in gergo _SYNACK_. B invia ad A.
3. A riceve SYNACK, e genera un nuovo segment di conferma, detto_ ACK_: SYN=0, Acknowledgment Number = (Seq. Number del server +1), Sequence Number = (Seq. Number del segment SYN iniziale +1). Invia a B. Appena B riceve ACK, toglie la entry dalla Server Queue e aggiunge la entry in memoria per la gestione delle connessioni attive.

A questo punto A e B si scambiano pacchetti.

<img width=500 src="/.media/fir3.png" />

---
Fonti:
- Kurose, Ross: "Reti di calcolatori e Internet", cap. 4.3.1 e 4.3.2
- Slides e lezioni del corso
