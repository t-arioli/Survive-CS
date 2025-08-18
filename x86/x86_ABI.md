# x86 Application Binary Interface
| [Torna su](/x86/README.md)|
|------------------------------|
> **Prerequisiti**
>
> [Assunzioni del corso](/Assumptions.md)
>
> [x86 Instruction Set Architecture](./x86_ISA.md)

È l'interfaccia (l'insieme di regole e convenzioni) tra Sistema Operativo e eseguibile a livello di linguaggio macchina, quindi come chiamare le routine di sistema, come accedere e gestire la memoria, quali registri usare e come usarli, come caricare le librerie. In estrema sintesi, stabilire in anticipo _come_ l'eseguibile userà le risorse di sistema (hardware e OS) in modo che l'esecuzione segua correttamente il suo flusso. 

## ELF
Nell'ABI x86, il formato ELF è la specifica di come deve essere un file binario. 
> [Vedi sezione **"Binari ELF"**](./abi/ELFs.md)

## Stack
Lo Stack ("pila") è una struttura dati LIFO usata per gestire le funzioni: variabili locali e indirizzi di ritorno. È mappata su una specifica area di memoria al momento dell'esecuzione del binario, e cresce dagli indirizzi alti verso gli indirizzi bassi. Essendo LIFO bisogna avere sempre un riferimento all'indirizzo in cima ad esso e questo si trova all'interno del registro ESP (**Stack Pointer**).

Le operazioni di accesso allo stack sono la `push` (aggiunta di un valore in cima alla pila) e `pop` (rimozione del valore dalla cima della pila e caricamento in un registro).
> [Vedi la sezione **"Istruzioni di movimento dei dati"** nella x86 Instruction Set Architecture](./x86_ISA.md#istruzioni-di-movimento-di-dati) per la definizione di come funzionano le due istruzioni
 
## Calling conventions
La chiamata di funzione è implementata grazie allo stack, ma lo stack è semplicemente una struttura dati. Le **calling conventions** sono regole che definiscono proprio _come_ usare lo stack, come caricare i parametri da passare da una funzione all'altra e in che ordine, cosa salvare oltre ai parametri, quale funzione è responsabile del salvataggio di quali registri, ecc. Il compilatore, l'OS e il linguaggio rispettano queste convenzioni (una volta concordato quale usare al momento della compilazione).

Le due principali sono:
- **_cdecl**: default per compilatori C x86.
  - gli argomenti sono passati sullo stack, **da destra a sinistra**.
  - il chiamante rimuove i parametri dallo stack dopo che il chiamato ha finito l'esecuzione (non durante!)
  - il registro contenente il valore di ritorno è EAX.
  - il chiamante si occupa di salvare il contenuto di EAX, ECX ed EDX sullo stack, mentre gli altri sono responsabilità del chiamato.
- **_fastcall**: default per compilatori C x86_64.
  - i parametri sono passati **da destra a sinistra** prima usando i registri (in ordine) RDI, RSI, RDX, RCX, R8, R9 e poi, se necessario, caricando sullo stack
    (sempre continuando da destra verso sinistra).
  - il chiamante rimuove i parametri dallo stack dopo che il chiamato ha finito l'esecuzione.
  - il registro contenente il valore di ritorno è RAX (e RDX, se il valore di ritorno è a 128 bit).
  - il chiamante si occupa di salvare il contenuto di RAX, RDI, RSI, RDX, RCX, R8, R9, R10, R11 sullo stack, mentre RBX, RSP, RBP, R12, R13, R14, e R15 sono responsabilità del chiamato.
> [Vedi sezione **"Chiamata di funzione"**](./abi/FunctionCall.md) per i dettagli su come è definita una calling convention.

---
Fonti:
- Slides e lezioni del corso
