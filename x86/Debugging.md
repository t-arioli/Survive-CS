# Debugging in x86
| [Torna su](/x86/README.md)|
|------------------------------|
> **Prerequisiti**
>
> [Assunzioni del corso](/Assumptions.md)
>
> [x86 Instruction Set Architecture](./x86_ISA.md)
>
> [x86 Application Binary Interface](./x86_ABI.md)

## ObjDump
`objdump` è il comando che permette di analizzare il contenuto dei file binari ELF, visualizzarne le sezioni e disassemblarli.

Descrizione completa: `$ man objdump`

Sintassi: `$ objdump --options BINARY`

Opzioni:
- `-x` tutti gli headers.
- `-d` disassembla il binario e mostra l'assembly delle varie sezioni.
- `-M intel` sintassi Intel (di default è AT&T)

## ReadELF
Mostra informazioni sulle strutture ELF di un file binario.

Descrizione completa: `$ man readelf`

Sintassi: `$ readelf --options BINARY`

Opzioni:
- `-h`: mostra ELF header.
- `-l`: mostra i program headers.
- `-S`: mostra i section headers.

## GDB
Debugger di GNU. 

Descrizione completa: `$ man gdb`

Sintassi: `gdb --options BINARY`

Comandi del debugger:
- `gdb> run`: esegue il programma binario caricato con il lancio del programma. per run con parametri: `run argv1 argv2`.
- `gdb> start`: avvia il programma ma si ferma alla prima istruzione
- `gdb> break TARGET` (o `br` o `b`): imposta un breakpoint. TARGET può essere il nome di una funzione, il numero di linea dell'intero eseguibile, la coppia <funzione+numero_riga_di_quella_f>, *indirizzo
- `gdb> watch EXPR` (o `w`): Imposta un watchpoint che ferma l’esecuzione quando il valore di EXPR viene modificato (write).
- `gdb> ni` (o `next` o `nexti` o `n`) / `next 4` : avanzi di un'istruzione assembly (o quante ne vuoi, ad esempio 4). Non entra in altre funzioni.
- `gdb> si` (o `stepi` o `step` o `s`): esegue la successiva istruzione entrando dentro la funzione chiamata. 
- `gdb> finish`: esegue il resto della funzione corrente e si ferma al ritorno, tornando al chiamante.
- `gdb> continue`: riprende l’esecuzione del programma fino al prossimo breakpoint o alla fine.
- `gdb> info`:
  - `gdb> info breakpoints`: elenca tutti i breakpoint attivi.
  - `gdb> info registers`: mostra lo stato dei registri CPU.
  - `gdb> info locals`: mostra le variabili locali nel contesto corrente.
  - `gdb> info args`: mostra gli argomenti della funzione corrente.
  - `gdb> info functions`: elenca tutte le funzioni conosciute.
  - `gdb> info files`: mostra i file caricati e i loro indirizzi.
  - `gdb> info source`: mostra informazioni sul file sorgente corrente.
  - `gdb> info stack`: mostra il backtrace (call stack).
  - `gdb> info frame`: mostra informazioni sul frame di stack corrente.
  - `gdb> info variables`: elenca le variabili globali e statiche.
  - `gdb> info sharedlibrary`: mostra le librerie condivise caricate.
  - `gdb> info line`: informazioni su una specifica linea di codice.
  - `gdb> info address`: mostra dove si trova una funzione o variabile in memoria.
  - `gdb> info program`: stato attuale del programma (es. posizione PC).
- Comandi per stampare/calcolo:
  - `gdb> p EXPR`         : Valuta e stampa l’espressione EXPR (o `gdb> print EXPR`)
  - `gdb> p/x EXPR`       : Stampa EXPR in formato esadecimale
  - `gdb> p/d EXPR`       : Stampa EXPR in formato decimale (default)
  - `gdb> p/o EXPR`       : Stampa EXPR in formato ottale
  - `gdb> p/t EXPR`       : Stampa EXPR in formato binario
  - `gdb> p/c EXPR`       : Stampa EXPR come carattere ASCII
  - `gdb> p/f EXPR`       : Stampa EXPR come numero in virgola mobile (float)
  - `gdb> p/a EXPR`       : Stampa l’indirizzo di memoria contenuto in EXPR
  - `gdb> p/n EXPR`       : Stampa EXPR in formato naturale (default)
  - `gdb> ptype TYPE`     : Mostra la definizione del tipo TYPE
  - `gdb> print EXPR`     : Alias di `p EXPR`, valuta e stampa EXPR
  - `gdb> set var EXPR=VAL`: Modifica la variabile EXPR assegnandole VAL
  - `gdb> set env NAME VAL`: setta variabile d'ambiente
  - `gdb> set args VAL`: setta argomenti
    
  EXPR in GDB può essere qualsiasi espressione valida in C (o nel linguaggio del debug target), ad esempio:
  - Una variabile (es. x, count)
  - Un’espressione aritmetica (es. x + 5, a * b - 3)
  - Un’espressione con puntatori (es. *ptr, arr[2])
  - Una chiamata a funzione (es. strlen(str))
  - Accesso a membri di struct/unione (es. obj.field, p->member)
  - Espressioni logiche (es. x > 0 && y < 10)
  - Cast di tipi (es. (int)f)
- `gdb> disassemble FUNZIONE/INDIRIZZO` (o `disass`):  mostra il codice assembly
- `gdb> catch syscall`: Imposta un breakpoint che si attiva quando viene eseguita una syscall.
- `gdb> search PATTERN`: Cerca nel programma in memoria la sequenza di byte o stringa PATTERN specificata.
  
Opzioni:
- `-tui`: text user interface
- `--args`: argomenti runtime
  
File ~/.gdbinit: script di configurazione che GDB legge all’avvio, permette la configurazione:
- set history save on
- set follow-fork-mode child: se un processo genera un figlio, segue questo e non aspetta invece che finisca senza tracciarlo.
- set disassembly-flavor intel: sintassi intel

## PwnDBG
Plugin di GDB che migliora il debugging di programmi binari, aggiungendo comandi e visualizzazioni avanzate specifiche per il reverse engineering e l’analisi di exploit.

Installazione: [qui](https://pwndbg.re/pwndbg/latest/setup/)

Comandi:
- `pwndbg> vmmap`:  mostra la mappa delle regioni di memoria del processo debugged, inclusi indirizzi, permessi e nomi delle sezioni.
- `pwndbg> stack`: mostra una visualizzazione dettagliata dello stack corrente, con valori, indirizzi e possibili simboli associati.

## STrace
Traccia e mostra tutte le chiamate di sistema (syscall) effettuate da un programma durante la sua esecuzione.

## LTrace
Traccia le chiamate a funzioni di libreria (libc e altre) eseguite da un programma durante l’esecuzione.

## DMesg
Mostra i messaggi del kernel Linux, utili per vedere errori hardware, crash, o messaggi di sistema rilevanti durante il debugging.

---
Fonti:
- [GDB](http://www.gnu.org/software/gdb/)
- [PwnDBG](https://github.com/pwndbg/pwndbg)
- Slides e lezioni dal corso
- [Manuale di Linux](https://man7.org/linux/man-pages/)
