# Chiamata di funzione

| Parte della sezione su ABI |
|------------------------------|
| Questa pagina è un approfondimento della sezione [x86 Application Binary Interface](../x86_ABI.md). |

> **Prerequisiti**
>
> [Assunzioni del corso](/Assumptions.md)
>
> [Assembly x86](../x86_ISA.md)
> 
> [Binari ELF](./ELFs.md)
>
> [ABI](../x86_ABI.md)

Questa sezione descrive la chiamata di funzione secondo la calling convention **_cdecl** (x86).

Consideriamo ad esempio:
```
  cvar = foo(avar, bvar);
```
Le fasi con cui viene implementata questa chiamata sono:
### 0: Push di EAX, ECX ed EDX sullo stack (opzionale)
Se questi registri servono dopo il ritorno dalla funzione al chiamante (lo deduce il compilatore in fase di compilazione) allora vengono pushati sullo stack. In base all'ABI sono responsabilità del chiamante questi registri, mentre il chiamato sarà libero di usarli.

### 1: Push dei parametri sullo stack
La lettura dei parametri viene fatta da destra verso sinistra. La push fa automaticamente `esp-0x4`, quindi lo spazio sullo stack è incrementato automaticamente. 
Per esempio, prendendo degli offset casuali 0x14 (20 in decimale) e 0x18 (24 in decimale):
```
  pushl -0x14(%ebp) # push di bvar sullo stack
  pushl -0x18(%ebp) # push di avar sullo stack
```
Lo stack ora risulta nello stato seguente:
```
INDIRIZZI ALTI

|----------------------| <- ebp
|   words gia allocate |
|----------------------| <- ebp-0x14 (20B sotto $ebp)
|         bvar         |
|----------------------| <- ebp-0x18 (24B sotto $ebp)
|         avar         |
|----------------------| <- esp

INDIRIZZI BASSI
```
### 2: Call
L'istruzione `call` è la composizione di `push eip` e `jmp <ADDRESS>`. L'indirizzo di ritorno attualmente in `eip` viene salvato sullo stack (è l'indirizzo dell'istruzione successiva a quella attuale, 
quindi l'istruzione da eseguire non appena si ritornerà dalla funzione `foo()`), dopodiché si procede all'effettivo salto verso la funzione. 

Per esempio, immaginando che l'indirizzo di `foo()` sia a 0x8048484:
```
  call <foo> # tradotto in:
             #   push %eip
             #   jmp 0x8048484
```
Lo stack ora risulta:
```
INDIRIZZI ALTI

|----------------------| <- ebp
|   words gia allocate |
|----------------------| <- ebp-0x14 (20B sotto $ebp)
|         bvar         |
|----------------------| <- ebp-0x18 (24B sotto $ebp)
|         avar         |
|----------------------|
|         eip          |
|----------------------| <- esp

INDIRIZZI BASSI
```
### 3: Function prologue
Prima di passare il controllo a `foo()`, dobbiamo assicurarci che, una volta completata, la funzione possa identificare nuovamente la parte di stack relativa alla funzione chiamante così
da poterci ritornare al momento della `return`.
Bisogna quindi salvare l'attuale valore di `ebp`, che indica il confine tra stack del chiamante e stack del chiamato. 

Una volta fatto, definiamo l'attuale `esp` come il nuovo `ebp` per `foo()` (è come se rendessimo lo stack trasparente a tutto quello allocato fin'ora). 

Questa parte è fatta dal chiamato (`foo()`) in base a **_cdecl** 
```
  pushl %ebp      # push del "vecchio" ebp sullo stack
  mov %esp, %ebp   # carica il valore di esp come nuovo ebp
```
Graficamente:
```
INDIRIZZI ALTI

|----------------------| <- ebp (chiamante)
|   words gia allocate |                                     
|----------------------| <- ebp-0x14 (20B sotto $ebp)-------|
|         bvar         |                                    |
|----------------------| <- ebp-0x18 (24B sotto $ebp)       |
|         avar         |                                    |
|----------------------|                                    |  Activation Record o Frame Stack
|     eip(chiamante)   |                                    | 
|----------------------|                                    |
|     ebp(chiamante)   |                                    |
|----------------------| <- ebp (foo)                       |
|words allocate da foo |                                    |
|----------------------| <- esp (foo)-----------------------|

INDIRIZZI BASSI
```
Lo spazio allocato sullo stack contenente parametri passati a `foo()` (`avar` e `bvar` nel nostro esempio), `eip`, `ebp` e variabili locali allocate da `foo()` è chiamate <b>Activation Record o Frame Stack</b>.

A questo punto viene effettivamente eseguito il codice di `foo()`.
### 4: foo() fa cose
In base all'ABI, è responsabilità del chiamato salvare i valori precedentemente salvati nei registri **callee-saved**: al termine dell'esecuzione dovrà poi ripristinarli in modo che ritornino come erano per il chiamante.

### 5: Function Epilogue (recall)
Al termine, bisogna restituire il controllo al chiamante. Prima, dobbiamo ristabilire lo stato della memoria come era prima della chiamata di `foo()`. 
Ciò avviene tramite due istruzioni, `leave` e `ret`. `leave` è la composizione di `mov ebp, esp` (che va a caricare il base pointer di `foo()` come stack pointer,
rendendo di fatto inacessibile tutto quello allocato sotto, il cosiddetto _cleanup_ o pulizia del chiamante) e `pop ebp` (che va ad estrarre il valore in cima allo stack, cioè proprio il base pointer del chiamante,
per inserirlo all'interno del registro `ebp`). La pop fa automaticamente `esp+0x4`. 
```
  leave # tradotto in:
             #   mov %ebp,%esp   
             #   pop %ebp
  ret   # return
```
Graficamente:
```
INDIRIZZI ALTI

|----------------------| <- ebp (chiamante)
|   words gia allocate |                                     
|----------------------| <- ebp-0x14 (20B sotto $ebp)
|         bvar         |                             
|----------------------| <- ebp-0x18 (24B sotto $ebp)
|         avar         |                             
|----------------------|                             
|     eip(chiamante)   |                             
|----------------------| <- esp dopo la pop                             
|     ebp(chiamante)   |                             
|----------------------| <- esp (ebp di foo)               
|words allocate da foo |                             
|----------------------|

INDIRIZZI BASSI
```
Le variabili locali di `foo()` vengono rese inaccessibili, ma non eliminate.

---
Fonti:
- Slides e lezioni del corso
