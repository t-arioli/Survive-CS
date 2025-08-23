# Autenticazione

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

