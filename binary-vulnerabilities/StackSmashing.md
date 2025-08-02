# Stack smashing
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
|----------------------|               ^
|         AAAA         |               |
|----------------------|               | Direzione di caricamento
|         AAAA         |               |
|----------------------| <- esp        |

INDIRIZZI BASSI
```
Il contenuto delle words già presenti sullo stack è stato sovrascritto!

Nella sezione [**ABI**](/x86/x86_ABI.md) abbiamo visto che la poszione delle variabili sullo stack durante una [chiamata di funzione](/x86/abi/FunctionCall.md) è definita ed è sempre quella: **cosa succederebbe allora se sovrascrivessimo lo stack fino a modificare il valore di EIP?**

## Fase 1: buffer overflow
> [Rivedi la struttura dei file ELF](/x86/abi/ELFs.md#struttura)

Definiamo **buffer overflow** quanto descritto sopra: il contenuto da inserire nel buffer "straborda" dallo spazio allocato. Questo comporta la sovracsrittura di valori precedentemente allocati. Se il contenuto è talmente lungo da raggiungere EIP salvato abbiamo, al rientro dalla funzione (che può anche essere il `main`, in quanto è invocato da `_start`), una classica **Segmentation fault**, in quanto il "nuovo" indirizzo presente in EIP non è la next instruction di `_start` ma un valore causale (che può appartenere ad altre aree di memoria o essere addirittura fuori dallo spazio di indirizzi virtuali).

> _start è il vero punto d’ingresso del programma a runtime, e (tra le altre cose) invoca main. È definito nella libreria **libc** fornita dal Linker.







---
Fonti:

http://phrack.org/issues/49/14.html#article
