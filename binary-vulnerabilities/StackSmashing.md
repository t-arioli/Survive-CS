# Stack smashing (o Buffer Overflows)
| [Torna su](/binary-vulnerabilities)|
|------------------------------|
> **Prerequisiti**
>
> [Assunzioni del corso](/Assumptions.md)
>
> [Assembly x86](/x86/x86_ISA.md)
> 
> [ABI](/x86/x86_ABI.md)
> 
> [Binari ELF](/x86/abi/ELFs.md)
>
> [Chiamata di funzione _cdecl](/x86/abi/FunctionCall.md)

## Introduzione
In C, diverse funzioni standard riempono un buffer (un array) senza effettivamente controllarne le dimensioni e senza porre limiti sul numero di caratteri in input: `strcpy`, `strcat`, `fgets`, `gets`, `sprintf`, `scanf`, ecc.
Se al momento del caricamento di un array, il contenuto inserito "straborda" (è di dimensioni maggiori di quelle allocate inizialmente per l'array) di fatto il contenuto continua l'allocazione sullo stack corrompendo valori già presenti.

Esempio: consideriamo
```
  char buf[8];
  gets(buf);
```
Lo stato dello stack prima della `gets()` è:
```
INDIRIZZI ALTI

|----------------------| <- ebp
|   words gia allocate |
|----------------------| 
|         buf[4-7]     |
|----------------------|
|         buf[0-3]     |
|----------------------| <- esp

INDIRIZZI BASSI
```
Ora consideriamo di inserire **più di 8 caratteri**: lo stato dello stack a questo punto sarà:
```
INDIRIZZI ALTI

|----------------------| <- ebp
|   AAAds gia allocate |
|----------------------| 
|         AAAA         |
|----------------------|
|         AAAA         |
|----------------------| <- esp

INDIRIZZI BASSI
```
Il contenuto delle words già presenti sullo stack è stato sovrascritto!

Nella sezione [**ABI**](/x86/x86_ABI.md) abbiamo visto che la poszione delle variabili sullo stack durante una [chiamata di funzione](/x86/abi/FunctionCall.md) è definita ed è sempre quella: **cosa succederebbe allora se, prima del rientro da una funzione, sovrascrivessimo lo stack fino a modificare il valore di EIP salvato da ripristinare?**

## Fase 1:

---
Fonti:

http://phrack.org/issues/49/14.html#article
