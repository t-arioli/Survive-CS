# x86 Instruction Set Architecture
| [Torna su](/x86/README.md)|
|------------------------------|

> **Prerequisiti**
>
> [Assunzioni del corso](/Assumptions.md)

L'ISA è l'insieme di istruzioni e operazioni che si possono eseguire in una microarchitettura. L'ISA è l'interfaccia logica verso l'hardware (_"come invocare l'hardware"_), mentre la microarchitettura è l'implementazione fisica. Il design è CISC (Complex Instruction Set Computer).

> Date le [**assunzioni del corso**](/Assumptions.md) del corso consideriamo x86 a 32 bit e in alcuni casi a 64, ma comunque solo il core dell'ISA
>

## Registri
I registrano conservano i dati prima del trasferimento in memoria primaria. Sono la "memoria" più vicina al processore. 

- Registri General Purpose:
  - per uso generico (EAX, EBX, ECX, EDX),
  - per conservare Source Index e Destination Index nelle operazioni che coinvolgono stringhe (ESI, EDI),
  - per gestire Base Pointer e Stack Pointer alle aree di memoria (EBP, ESP).
- Instruction Pointer (EIP): registro che conserva l'indirizzo dell'area di memoria contenente la prossima istruzione. Non modificabile direttamente ma solo con `jmp`, `call` e `ret` (vedi dopo) o leggendo dallo Stack.
- EFLAGS: singolo registro dove ognuno dei 32 bit salva lo stato della computazione. Ogni bit è un flag booleano. 
  - Program status: indicano tutti gli esiti di una computazione: overflow, sign, zero, auxiliary carry (BCD), parity, carry.
  - Program control: definicono il controllo dell'esecuzione.
  - System: definiscono le operazioni che coinvolgono routine del kernel.

    <img height=500 src="/.media/x86_ISA1.png" />
    

- _Segments registers_ (ignora).

I registri hanno tutti il prefisso E per _Extended_ in quanto sostituiscono la precedente microarchitettura a 16 bit (Intel 8086). 
> AH (A High) = 8 bit
> 
> AL (A Low) = 8 bit
> 
> AH + AL = AX = 16 bit
> 
> EAX = 32 bit
<img height=500 src="/.media/x86_ISA2.png" />

## Dimensione dei dati
**1 WORD = 2B = 16 bit**

DWORD (Double WORD) = 4B

QWORD (Quad WORD) = 8B

## Sintassi Assembly
Esistono due principali sintassi:

- Intel: default in programmi Windows, di lettura più immediata. Ha la forma `OPERATION` `DESTINATION`, `SOURCE`
  > Esempio: `mov eax, 0h` o `mov [ebx+4h],0h`
- AT&T: default in programmi UNIX.  Ha la forma `OPERATION` `SOURCE`, `DESTINATION`
  > Esempio: `movl $0x0, %eax` o `movl $0x0,0x4(%ebx)`

Le singole istruzioni, quando tradotte in codice macchina, sono composte da OPCODE + OPERANDS:

- OPCODE: un codice per ogni operazione: mov da registro a registro, mov da specifico registro, OGNI SINGOLA COMBINAZIONE HA UN SUO OPCODE.
  Può essere presente anche un prefisso per la size (8, 16... bit). Tutti gli opcode + prefissi sono definiti nel manuale dell'ISA.
- OPERANDS: un codice per ogni coppia di registri o singolo valore in esadecimale.


### Istruzioni di movimento di dati
- Move: l'istruzione principale è la `mov` (in AT&T `movl` per 32 bit, `movb` per 8 bit e `movw` per 16 bit): 
   ```
    mov DEST, SOURCE      #INTEL
    movl SOURCE, DEST     #AT&T
    ```
  - Valore immediato a registro
    ```
    # Carica 4 in EAX
    mov eax, 4h      #INTEL
    movl $0x4, %eax  #AT&T
    ```
  - Registro a registro
    ```
    # Copia contenuto di EBX in EAX
    mov eax, ebx     #INTEL
    movl %ebx, %eax  #AT&T
    ```
  - Memoria a registro
    ```
    # Copia contenuto puntato da EBX (*EBX) in EAX
    mov eax, [ebx]      #INTEL
    movl (%ebx), %eax   #AT&T
    # Copia contenuto puntato 4 celle dopo quello puntato da EBC (*EBC +4 ) in EAX
    mov eax, [ebx + 4h]   #INTEL
    movl 0x4(%ebx), %eax  #AT&T
    ```
    > **Nota bene**:
    >
    > - La memoria primaria (RAM) è **indirizzata a singolo byte** (1 byte = 1 indirizzo), a differenza dei registri (4 byte)
    >   
    > - In AT&T, **$ indica un valore immediato**, mentre gli offset si definiscono in semplice esadecimale.
    >
  - Memoria a memoria
    **Non valido!**
- Load Effective Address: carica direttamente un indirizzo di memoria calcolato (di solito partendo da un indirizzo contenuto in un registro) senza accedere alla memoria.
  ```
  # Copia il contenuto di EAX (considerato come indirizzo di memoria da salvare) direttamente in EBX (senza accedere):
  lea ebx, [eax]       #INTEL
  lea (%eax), %ebx     #AT&T
  ```
  Molto utile nel calcolo di indirizzi direttamente partendo da offset e senza accedere alla memoria:
  ```
  # Esempio (INTEL):
  # ebx contiene 0x00403A40
  lea eax, [ebx]
  # eax contiene 0x00403A40
  lea eax, [ebx + 8]
  # eax contiene 0x00403A48
  mov eax, [ebx+8]
  # eax contiene il contenuto di 0x00403A48
  ```
- Push: carica il contenuto di un registro o di un valore immediato in cima allo Stack e decrementa il valore di ESP di quanto è lo spazio che è stato appena allocato in modo che ESP punti effettivamente alla nuova cima dello stack.
  ```
  push SOURCE      #INTEL
  push SOURCE      #AT&T
  ```
  ed è equivalente a:
  ```
  # push eax, INTEL
  sub esp, 4
  mov DWORD PTR [esp], eax
  
  # push %eax, AT&T
  subl $4, %esp
  movl %eax, (%esp)
  ```
- Pop: carica il contenuto in cima allo Stack (rimuovendolo) in un registro e aumenta il valore di ESP di quanto è lo spazio che è stato appena deallocato in modo che ESP effettivamente "si abbassi". Equivalente a:
  ```
  # pop eax, INTEL
  mov eax, DWORD PTR [esp]
  add esp, 4
  
  # pop %eax, AT&T
  movl (%esp), %eax
  addl $4, %esp
  
  ```
> **Nota bene**: non credo si possa (o sia interessante) allocare/deallocare meno di 4B (2 Words), sicuramente di piu è impossibile in un'istruzione sola.
  
### Istruzioni aritmetiche
- Addizione: `SOURCE` + `DESTINATION` e salva in `DESTINATION`
  ```
  add DEST, SOURCE      #INTEL
  addl SOURCE, DEST     #AT&T
  ```
  Immediate/Registro/Memoria verso Registro/Memoria
- Sottrazione: `DESTINATION` - `SOURCE` e salva in `DESTINATION`
  ```
  sub DEST, SOURCE      #INTEL
  subl SOURCE, DEST     #AT&T
  ```
  Immediate/Registro/Memoria verso Registro/Memoria
- Moltiplicazione: `OPERAND IMPLICITO` * `SOURCE` e salva in `DESTINATION IMPLICITA`
  ```
  mul SOURCE     #INTEL
  mul SOURCE     #AT&T
  ```
  OPERAND IMPLICITO: il registro EAX (o AX o AL)
  
  DESTINATION IMPLICITA: dipende da SOURCE:
  - se è un registro a 8 bit, viene scelto come operando implicito AL (8 bit)
    mentre DESTINATION sarà AX (in quanto il risultato del prodotto tra due numeri a 8 bit sarà un numero a 16 bit), sovrascrivendo quindi l'operando implicito (AL è la parte "low" di AX).
  - se è un registro a 16 bit, viene scelto come operando implicito AX (16 bit) e il risultato sarà a 32 bit:
    i MSBs andranno in DX (i primi 16 bit)
    mentre i LSBs andranno in AX (gli ultimi 16 bit), sovrascrivendo l'operando implicito.
  - se è un registro a 32 bit, viene scelto come operando implicito EAX (32 bit) e il risultato sarà a 64 bit:
    i MSBs andranno in EDX (i primi 32 bit)
    mentre i LSBs andranno in EAX (gli ultimi 32 bit), sovrascrivendo l'operando implicito.
    
  Esiste anche la versione con segno `imul`.
- Divisione: `OPERAND IMPLICITO` / `SOURCE` e salva in `DESTINATION IMPLICITA` (+ `MODULE IMPLICITO`)
  ```
  div SOURCE     #INTEL
  div SOURCE     #AT&T
  ```
  OPERAND IMPLICITO: dipende da SOURCE:
  - se è un registro a 8 bit, viene scelto come operando implicito AX (16 bit) in modo da dividere un numero a 16 bit con uno a 8,
    e il risultato sarà a 8 bit:
    quindi DESTINATION sarà AL e MODULE (il resto) sarà AH,
    sovrascrivendo quindi l'operando implicito (AL è la parte "low" di AX, AH quella "high").
  - se è un registro a 16 bit, viene scelto come operando implicito la concatenazione DX:AX in modo da dividere un numero a 32 bit
    (con MSBs i 16 in DX e LSBs i 16 in AX)
    con uno a 16, e il risultato sarà a 16 bit: quindi DESTINATION sarà AX e MODULE (il resto) sarà DX, sovrascrivendo quindi gli operandi impliciti.
  - se è un registro a 32 bit, viene scelto come operando implicito la concatenazione EDX:EAX in modo da dividere un numero a 64 bit (con MSBs i 32 in DX e LSBs i 32 in AX) con uno a 32, e il risultato sarà a 32 bit: quindi DESTINATION sarà EAX e MODULE (il resto) sarà EDX, sovrascrivendo quindi gli operandi impliciti.
    
  Esiste anche la versione con segno `idiv`.
- Comparazione: svolge `OPERAND 1` - `OPERAND 2` senza salvare il risultato e setta il bit ZF del registro EFLAGS a 1 se il risultato è 0 (sono uguali), a 0 se il risultato è diverso da 0 (sono diversi) (più altri bit di EFLAGS ma ignoriamo)
  ```
  cmp OPERAND1, OPERAND2    #INTEL
  cmp OPERAND1, OPERAND2    #AT&T
  ```
- Test: svolge `OPERAND 1` AND `OPERAND 2` senza salvare il risultato e setta il bit ZF del registro EFLAGS a 1 se il risultato è 0 (sono uguali), a 0 se il risultato è diverso da 0 (sono diversi) (più altri bit di EFLAGS ma ignoriamo)
  ```
  test OPERAND1, OPERAND2    #INTEL
  test OPERAND1, OPERAND2    #AT&T
  ```
### Istruzioni logiche
- Negazione: sovrascrive in un registro il contenuto negato in complemento a due.
  ```
  neg SOURCE         #INTEL
  negl SOURCE        #AT&T
  ```
  (più vengono salvati bit di EFLAGS ma ignoriamo)
- AND: `SOURCE` AND `DESTINATION` e salva in `DESTINATION`
  ```
  and DEST, SOURCE      #INTEL
  andl SOURCE, DEST     #AT&T
  ```
  (più vengono salvati bit di EFLAGS ma ignoriamo)
- OR:  `SOURCE` OR `DESTINATION` e salva in `DESTINATION`
  ```
  or DEST, SOURCE      #INTEL
  orl SOURCE, DEST     #AT&T
  ```
  (più vengono salvati bit di EFLAGS ma ignoriamo)
- XOR: `SOURCE` XOR `DESTINATION` e salva in `DESTINATION`
  ```
  xor DEST, SOURCE      #INTEL
  xorl SOURCE, DEST     #AT&T
  ```
  (più vengono salvati bit di EFLAGS ma ignoriamo)
- NOT: sovrascrive in un registro il contenuto negato bit a bit.
  ```
  not SOURCE         #INTEL
  notl SOURCE        #AT&T
  ```
### Istruzioni di controllo
- Salto condizionato: salta ad un indirizzo (o ad un offset) solo all'avverarsi di una condizione (es. `jz 0x080483ad`). La condizione è definita sullo stato di EFLAGS (se un bit ha un determinato valore, allora condizione vera/falsa).
  - `jo`: salta se attivo il flag "Overflow" (OF)
  - `jno`: salta se non attivo OF
  - `js`: salta se attivo il flag "Sign" (SF) cioè il risultato di un'operazione è negativo in aritmetica con segno.
  - `jns`: salta se non attivo SF
  - `je`: salta se è il flag "Zero" (ZF) è attivo (vedi `cmp`).
  - `jne`: salta se ZF è non attivo.
  - `jg`: controlla vari flags, di fatto usato dopo `cmp` per verificare se SOURCE > DEST.
  - `jl`: come sopra ma minore.
  - (altri che ignoriamo)
    > **Nota bene**: EFLAGS viene aggiornato dopo ogni singola istruzione! Quindi di fatto la condizione viene valutata sull'esito dell'istruzione appena precedente.
    
- Salto incondizionato: salta sempre verso quell'indirizzo (caricando il valore in EIP) o offset (sommandolo a quello già presente in OFFSET).
  
  `jmp ADDRESS/OFFSET`
- Chiamata: l'istruzione `call` pusha sullo stack il valore di EIP e salta all'indirizzo della funzione da chiamare. Equivalente a:
  ```
  push eip
  jmp CALLEE
  ```
- Return: l'istruzione `ret` carica il valore in cima allo stack in EIP. Equivalente a:
  ```
  pop eip
  ```
### Altre istruzioni
- No operation: semplicemente passa all'istruzione successiva. Il suo OPCODE è **0x90**.

  `nop`

- Interrupt di sistema: genera un'interruzione software con passaggio di controllo alla routine specificato dal valore.
  
  `int VALUE`

  Per esempio `int 0x80` o `int 80h` indica l'invocazione della syscall in Linux 32 bit.
  > **Nota bene**: in Linux 64 bit l'istruzione è sostituita da `syscall`, mentre in Windows da `sysenter`

## x86_64
I registri passano da 32 a 64 bit, seguendo la logica sopra definita (ora definiti RAX, RBX, RCX, RFLAGS, ecc.). Inoltre vengono aggiunti 8 nuovi registri _General Purpose_: R8, R9, ... , R15.

## Endianness
> Ricorda:
>
> Big Endian: il MSB è memorizzato nell'indirizzo più basso. Procedendo la lettura di memoria si arriva al LSB.
>
> Little Endian: il LSB è memorizzato nell'indirizzo più basso. Procedendo la lettura di memoria si arriva al MSB.

x86 è Little Endian.

---
Fonti:
- Slides e lezioni del corso
