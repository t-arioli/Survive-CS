# Autenticazione
| [Torna su](/README.md)|
|------------------------------|

Identificazione = un'entità dichiara il proprio identificativo

Autenticazione = un'entità fornisce una prova che certifica la sua identità. Può essere unidirezionale (A si autentica davanti a B) o bidirezionale (anche B poi si autentica di fronte ad A).

3 fattori dell'autenticazione
- Conoscenza: password, PIN, stretta di mano particolare, parola d'ordine
- Possesso: Key, smart card, token, chiave della porta
- Identità: voce, impronta digitale, volto

## Passwords e PIN
Costano poco, facili da deployare, poche barriere tecniche, ma possono essere rubate, snooped (spiate), indovinate, cracked (enumerate fino a trovarle).

Contromisure: cambio frequente/scadenza, lunghe, caratteri speciali, non correlate con user
- contromisure contro snooping: cambiare spesso
- contro cracking: commplessità (anche cambiare ma meno impattante)
- contro indovinare: non essere correlate con user (e anche che siano complesse e cambiarle spesso ma meno impattante)

Due superfici di attacco: quando si scambia la password nel momento dell'autenticazione e quando la si conserva in locale. 
- **Scambio di password sicuro**: per minimizzare il rischio che la password venga rubata durante l'autenticazione (che è di fatto uno scambio di secrets) ci sono diverse strategie:
  - **Mutual authentication**: anche il server si autentica verso il client, in modo da garantire che non sia in corso un MITM attack, in maniera del tutto analoga a quella inversa.
  - **Challenge-response**: il server invia un challenge (random data) da hashare con la password in modo che non venga inviata la password. Inoltre il challenge deve essere random per evitare **replays attack**.
- **Storage sicuro**: proteggere il file dove sono salvate le credenziali in maniera cifrata, con i giusti privilegi 

## Token
In aggiunta alle passwords, difficili da deployare, possono andare persi.

### One-Time Password generators

- **Static OTP lists**
- **TOTP**

### Smart cards

## Biometrics
Alto livello di sicurezza, difficili da deployare

### Fingeprint

## Single Sign On (SSO)
Si elegge un host trustato e gli utenti si loggano ad esso. Gli altri host chiedono all'host trustato di verificare se lo user è autenticato

---
Fonti:
- Slides e lezioni del corso
