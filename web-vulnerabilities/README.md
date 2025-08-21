# Sicurezza delle applicazioni Web
| [Torna su](/README.md)|
|------------------------------|

> **Prerequisiti**
>
> Come funziona HTTP
> 
> Cosa è una web application a 3 livelli
>

## Introduzione
Le web applications espongono metodi e contenuti pubblici, e sono costrutite su un protocollo stateless (HTTP) che offre un servizio debole di autenticazione (almeno HTTP).

Nello sviluppo di applicazioni web si concepisce i client come parte integrante dell'architettura ma la realtà è che non bisogna mai fidarsi del client né di ciò che invia. Server quindi **filtrare** il contenuto che viene inviato verso  web server.

### Filtering
Filtrare dati non fidati non è facile, esistono 3 approcci:
- **Blacklisting**: scartare tutti i valori non ammessi noti
- **Whitelisting**: permettere solo un insieme di valori noti (più sicuro)
- **Escaping**: trasformare caratteri speciali in caratteri non dannosi

## Code injection

Ogni volta che dati provenienti da fonti non fidate vengono analizzati da un parser (un interprete) capace di interpretare certe sequenze _come istruzioni_ e non come semplice testo, abbiamo davanti agli occhi una vulnerabilità.

### Cross Site Scripting
> [Vedi sezione **"Cross Site Scripting"**](./XSS.md)
> 
Permettendo la HTTP POST di un contenuto testuale, si sta indirettamente permettendo di aggiungere del codice (ad esempio JavaScript) al web server.

Più dettagli nella sezione apposita.

### SQL Injection
> [Vedi sezione **"SQL Injection"**](./SQLinjection.md)
>
Nella URL sono spesso presenti **parametri** necessari al web server, che altro non sono che un'altra forma di input diretto verso esso. Senza un adeguato filtering, questi parametri (se usati per query al DB) diventano un accesso diretto ai dati per visualizzarli e/o modificarli.

Più dettagli nella sezione apposita.

## Information leaks
> **Ricorda**:
> - Web server (es. Nginx/Apache): esposto all’esterno, gestisce richieste e sicurezza
> - Application server (es. Tomcat/WildFly/JBoss): dietro il web server, esegue la logica applicativa
>   
A fronte di input anomali o stati non previsti, il web server potrebbe "farsi scappare" informazioni utili e rilevanti per un potenziale attacco:
- **Messaggi di errore** dettagliati: in fase di sviluppo sono molto importanti ma possono contenere dati sensibili o dettagli sulla configurazione
- **Side channels**: differenze nei messaggi di errori restringono il campo di ricerca sui dati. Per esempio "username not found" è diverso da "password mismatch" (effetto colaterale non intenzionale)
- Tracce di **debug**: non dovrebbero esserci in produzione, anche queste rilevano dettagli infrastrutturali su percorsi, architettura, ecc.
- **Reflected XSS**: inserendo uno script che viene aggiunto poi ad un messaggio di errore si ha un modo per eseguire tale script. Facciamo un esempio:
  
  Se un sito genera un messaggio di errore frontend "username <USENAME_INSERITO> errato" e al posto di USERNAME_INSERITO inserisco uno script, nel momento in cui viene generato il messaggio di errore, il browser eseguirà tale script! Ed avere accesso a cookie, DOM, ...

La regola è mostrare all’utente finale solo messaggi di errore generici e sicuri mentre loggare i dettagli solo lato server e in un canale protetto.

### URL parameter tampering
URL parameter tampering è una tecnica di attacco in cui l’aggressore modifica manualmente i **parametri** presenti nell’URL di una richiesta HTTP per influenzare il comportamento dell’applicazione. Ad esempio, con `http://www.example.com/userId=*` recuperare i dati di tutti gli utenti registrati sul web server o `http://www.example.com/role=admin` per avere privilegi di amministratore.

È un concetto più ampio dalla SQLi che in molti casi la include: non ha l'obiettivo di fare solo query manipolate, ma di usare l'URL come strumento per cambiare stato al web server. 

### Directory/Path Traversal
Vulnerabilità che permette ad un utente di accedere a file o cartelle fuori dall’area prevista, manipolando il **percorso** usato. Ad esempio `http://www.example.com/%2f .. %2f .. %2f .. %2f .. %2f .. %2fetc/passwd` (`%2f` viene decodificato come `/`) ha l'effetto di fare `../../../../../../etc/passwd` e visualizzare gli users locali sulla macchina che hosta il web server.

## Password security
> [Rivedi la sezione sull'autenticazione]()
>
Come già detto:
- Password mai storate in file plain/text, ma richiedono salting e hashing.
- Attenzione ai reset scheme (no password temporanee, no solo domande alternative).
- Protezione dai brute force, settare un massimo di tentativi di login.
- Rendere gli account non numerabili.
- Bloccare indirizzi IP che tentano attacchi.

## Cookies
HTTP è un protocollo stateless, che inoltre non permette al server di salvare alcun dato sul client (a differenza dell'inverso). I cookie sono stati introdotti proprio per sopperire a questa mancanza e far diventare così HTTP di fatto un protocollo stateful. L'idea originale era conservare la customizzazione del sito sul client, ma vengono spesso per la gestione dell'autenticazione dell'utente e della sessione. 

Creazione di una sessione:
1. Utente invia credenziali invocando `/login`
2. Il web server genera e salva un SessionId (SID) `user=foo <-> 1K3Vu1r3`
3. Il web server risponde con un Cookie contenente quel SID:
   ```
   Set-Cookie: SSID=1K3Vu1r3;
   Domain=foo.com; Path=/;
   Expires=Wed, 13 Jan 2021 22:23:01
   GMT; Secure; HttpOnly
   ```
   Il Cookie è conservato nel campo `Set-Cookie` dell'header HTTP.
4. Il browser dell'utente salva il SessionId per le future richieste al web server, e lo metterà (solo il SID) nell'header di ogni richiesta successiva che farà al server.

Rischi nella sicurezza:
- Bisogna evitare che il token sia prevedibile, non un semplice incremento nel valore quindi. Bisogna evitare il rischio di **spoofing**. 
- Terminazione: quando termina una sessione? come chiuderla in maniera sicura? come gestire le sessioni attive ma in stallo? Ogni token deve avere una durata ragionevole, tendendo conto che la scadenza all'interno del Cookie è manomettibile! Quindi non verificare la scadenza solo lato client. 
- La conservazione della sessione dovrebbe essere cifrata lato client e server: cripta il cookie con una chiave memorizzata sul server (usare un nonce e una scadenza per evitare attacchi di replay) e memorizza i dati di sessione su server indicizzati da un valore casuale. Salva nel cookie quel valore casuale.

Siccome HTTP è stateless (noi stiamo simulando la statefulness con i Cookie) è sempre possibile:
- rubare i Cookie con un attacco XSS.
- brute force un SessionId debole.

### Cross Site Request Forgery
> [Vedi sezione **"Cross Site Request Forgery"**](./CSRF.md)
>
Più dettagli nella sezione apposita.

## Same Origin Policy
Seppur il codice sia eseguito solo nel browser, sono possibili tramite questo tutta una serie di operazioni:
- furto dei cookie
- hijack della sessione
- manipolazione della sessione e esecuzione di transazioni faudolente
- snooping
- navigare nei Downloads

Per questo tutti i web client implementano la policy **SOP** (**Same Origin Policy**): tutto il codice lato client proveniente dall'origin A (<PROTOCOL, HOST, PORT>) deve poter accedere _solo_ ai dati provenienti dalla stessa origin A. Nella pratica però questo confine è labile.

---
Fonti
- Slides e lezioni dal corso
- Gollmann: "Computer Security", cap. 18
- [Il mio progetto per il corso "_Tecnologie Informatiche per il Web_" del 2022](https://github.com/t-arioli/Progetto-TIW-2022)
