| [Torna su](/README.md)|
|------------------------------|

# Crittografia
Lo studio delle tecniche che permettono una comunicazione e una conservazione dei dati sicure in presenza di attaccanti. Definiamo **cryptosystem** (crittosistema) un sistema che prende in input un testo in chiaro (**plaintext**) e usando una funzione reversibile che prende in input (anche) una **chiave**, lo trasforma in uno testo cifrato (**ciphertext**) da cui è sempre possibile recuperare il testo originale soddisfatte le giuste condizioni.

In termini più matematici: 
- E(p,k) : **P** x **K** -> **C** è una funzione (**encryption function**) definita sugli insiemi di plaintexts e keys e che ha come codominio l'insieme dei ciphertexts C. P è l'insieme di tutti i possibili testi in chiaro, C è l'insieme di tutti i possibili testi cifrati e K è l'insieme detto **spazio di chiavi**. 
- D(p,k) : **C** x **K** -> **P** è una (**decryption function**) definita sugli insiemi di ciphertexts e keys e che ha come codominio l'insieme dei plaintexts P. 
  
Il crittosistema è corretto se per ogni testo appartenente a P, ci serve una coppia di chiavi k1 e k2 appartenenti a K tali che sia vera: D(E(ptx, k1), k2) = ptx

> P = {0,1}^l , C = {0,1}^m , K = {0,1}^k con l, m, k lunghezza di ptx, ctx e key

Vorremmo che il nostro crittosistema possedesse queste proprietà:
- **Confidenzialità**: il diritto di accedere ai dati, riservato a sole entità scelte.
- **Integrità**: l'impossibilità di modificare i dati senza così invalidarli.
- **Autenticità**: i dati e la loro origine sono certificati.
- **Non ripudiabilità** dei dati creati.

## Confidenzialità
Impedire a chiunque non autorizzato di essere in grado di comprendere i dati cifrati. Un attaccante può infatti recuperare questi, conoscere un sottoinsieme di testi in chiaro, manomettere i dati e osservare le reazioni di un’entità in grado di decifrare. Vogliamo un cifrario perfettamente sicuro, cioè il cui testo cifrato non da alcuna informazione su quale possa essere il testo in chiaro.

---
**Principi di Kerchoff**: un crittosistema è sicuro se: 
1. è praticamente, se non matematicamente (praticamente < matematicamente) inviolabile.
2. **la sicurezza sta nella segretezza della sua chiave, non nella segretezza del suo algoritmo.**
3. la chiave deve poter essere cambiata e comunicata facilmente
4. il sistema deve essere utilizzabile da non esperti
5. il sistema deve essere portabile
6. il sistema deve essere facile da usare
---
**Teorema di Shannon**: qualsiasi cifrario simmetrico <P,K,C,E,D> con |P| = |K| = |C| è perfettamente sicuro se e solo se:
- ogni chiave è usata con probabilità 1/|K|
- per ogni coppia (ptx, ctx) esiste una e una sola chiave tale che E(ptx, k) = ctx (e di conseguenza D(ctx, k) = ptx)
---
**Congettura di Nash**: consideriamo un cifrario con una chiave finita di lunghezza 𝜆 bit. Se le parti della chiave interagiscono in modo complesso nella determinazione dei loro effetti sul ciphertext, allora lo sforzo dell’attaccante per rompere il cifrario è dell’ordine di O(2^𝜆), mentre il proprietario della chiave impiega un effort di O(λ^2) per cifrare/decifrare. Per valori grandi di 𝜆 la differenza nello sforzo computazionale rende l'attacco impraticabile. 
> Per risolvere il cifrario devi per forza aver risolto un problema complesso in maniera efficiente (non a caso)
---
Costruire quindi un crittosistema (cifrario) tale che un attacco di successo implica aver risolto un problema computazionalmente complesso (equazioni non lineari, fattorizzazioni, logaritmi discreti, ...).

## Integrità

## Teoria dell'Informazione

# Autenticazione

# Access Control

---
Fonti:
