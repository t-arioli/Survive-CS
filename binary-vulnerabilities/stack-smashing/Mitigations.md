# Difese contro i buffer overflow 

| Parte della sezione su Stack smashing |
|------------------------------|
| Questa pagina è un approfondimento della sezione [Stack smashing](../StackSmashing.md). |

| Parte della sezione su Format string bugs |
|------------------------------|
| Questa pagina è un approfondimento della sezione [Format string bugs](../FormatStringBugs.md). |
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
>
> [Debugging](/x86/Debugging.md)
>
> [Stack smashing](../StackSmashing.md)

## Difese a livello di codice sorgente
- Uso accorto dei buffer
- Usare funzioni sicure della standard library: `strncpy`, `strncat`...
- Usare funzioni sicure BSD: `strlcpy`, `strlcat`...
- Usare linguaggi con gestione della memoria dinamica: Java, ...

## Difese a livello di compilatore
- Usare warnings al momento della compilazione (es. `gets`, `strcpy` senza limite di lunghezza)
- **Stack canaries**: nel momento in cui viene creato il **Frame Stack**, subito sotto viene allocato uno spazio detto appunto _Stack Canaries_. Il contenuto è generato in diverse maniere, per esempio randomicamente dal Kernel. Questo spazio è allocato tra l'EBP salvato del chiamante e le variabili locali del chiamato:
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
  |    stack canaries    |                             
  |----------------------|
  |words allocate da foo |                             
  |----------------------|
  
  INDIRIZZI BASSI
  ```
  Questo spazio non da nessun contributo alla normale esecuzione ma, se dovessere sovrascritto anche solo in parte, il processo viene killato. Non protegge però da overflows nelle variabili locali (protegge solo il frame stack). Questa soluzione è deriavata dal progetto _StackGuard_, parte del GCC.
  
  Tipi di stack canaries:
  - **Terminator canaries**: il canary è composto solo da caratteri EOL (`\0`) che impediscono così che lo stack possa essere copiato come stringa (terminerebbe prima di arrivare alle variabili) + impedisce di sovrascrivere il canary con un nuovo canary e "mascherare" l'avvenuto overflow.
  - **Random canaries**: valori generati casualmente.
  - **Random XOR canaries**: valori generai casualmente poi XOR con altri valori specifici (per esempio un return address) in modi che il canary cambi da area ad area ed impedisca di essere "ricopiato" sullo stack durante un buffer overflow per mascherare l'avvenuta modifica dello stack

- **Parameter copying**: ricopia i parametri passati al chiamato sotto la parte allocata per le variabili locali, in modo da proteggerli da eventuali overflow delle variabili locali. Deve essere fatto prima del variable reordering.
- **Variable reordering**: allocare tutti i vettori sullo stack prima delle altre variabili in modo che, in caso di overflow, non sovrascrivano variabili e finiscano nell'eventuale canary.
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
  |    stack canaries    |                             
  |----------------------|
  |      buffers         |                             
  |----------------------|
  |altre variabili locali|                             
  |----------------------|
  |  copia dei parametri |                             
  |----------------------|
  
  INDIRIZZI BASSI
  ```
Tutte queste protezioni vengono applicate con il flag GCC `-fstack-protector` usato nel momento della compilazione. Cambiano le funzioni alle quali vengono applicate: 
- `-fstack-protector`: solo funzioni con array locali ≥ 8 byte
- `-fstack-protector-strong`: solo funzioni che usano indirizzi di variabili locali, passano indirizzi, dichiarano array o usano variabili in registro
- `-fstack-protector-explicit`: solo funzioni con attributo `stack_protect` (marcate esplicitamente in fase di scrittura con `__attribute__((stack_protect))`
- `-fstack-protector-all`: tutte le funzioni
  
## Difese a livello di sistema operativo
- **Stack non eseguibile**: impedire l'esecuzione di istruzioni salvate in indirizzi di memoria dello stack. 
- **NX Bit**: flag hardware relativo ad una pagina di memoria (e settato da essa nel momento del caricamento in memoria) che specifica se quella sia una pagina eseguibile o no.
  
Queste protezioni non garantiscano nel caso di attacchi tipo [**ret2libc**](../StackSmashing.md#metodo-alternativo-2-ret2libc-return-to-libc).
- **ASLR**: Address Space Layout Randomization, lo spazio di indirizzi dello stack viene randomizzato ad ogni esecuzione.

---
Fonti:
- Slides e lezioni del corso
- ["Stack Protection"](https://www.proggen.org/doku.php?id=security:memory-corruption:protection:stack-protection)

