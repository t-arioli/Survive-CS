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

## Fase 1: buffer overflow (come sovrascriviamo)
> [Rivedi la struttura dei file ELF](/x86/abi/ELFs.md#struttura)

Definiamo **buffer overflow** quanto descritto sopra: il contenuto da inserire nel buffer "straborda" dallo spazio allocato. Questo comporta la sovracsrittura di valori precedentemente allocati. Se il contenuto è talmente lungo da raggiungere EIP salvato abbiamo, al rientro dalla funzione (che può anche essere il `main`, in quanto è invocato da `_start`), una classica **Segmentation fault**, in quanto il "nuovo" indirizzo presente in EIP non è la next instruction di `_start` ma un valore causale (che può appartenere ad altre aree di memoria o essere addirittura fuori dallo spazio di indirizzi virtuali).

> _start è il vero punto d’ingresso del programma a runtime, e (tra le altre cose) invoca main. È definito nella libreria **libc** fornita dal Linker.

Proviamo a modificare in maniera consapevole EIP. Ad esempio:
```
void function(int a, int b, int c) {
        char buffer1[5];
        char buffer2[10];
        int *ret;

        ret = (int *)(buffer1 + OFFSET);   //qui ora c'è $EIP del callee (main)
        (*ret) += 10;                       //incremento di 4 word (2 istruzioni), 4 word = 4*16 bit = 2*32 bit
}

void main(){
        int x;

        x = 0;
        function(1,2,3);
        x = 1;                             //istruzione da saltare, EIP originale
        printf("%d\n", x);                 //nuovo EIP
}

```
> [Rivedi come compilare](/Assumptions.md#Compilazione)

> [Rivedi come usare il debugger](/x86/Debugger.md)

_Domanda 1_: perché per saltare **1 istruzione C** dovremmo incrementare EIP di **2 istruzioni**? La risposta è che bisogna pensare in Assembly. Disassemblando il main vediamo:
```
pwndbg> disass main
Dump of assembler code for function main:
   0x0804918f <+0>:     push   ebp
   0x08049190 <+1>:     mov    ebp,esp
   0x08049192 <+3>:     push   ebx
   0x08049193 <+4>:     sub    esp,0x4
   0x08049196 <+7>:     call   0x80490a0 <__x86.get_pc_thunk.bx>
   0x0804919b <+12>:    add    ebx,0x2e59
   0x080491a1 <+18>:    mov    DWORD PTR [ebp-0x8],0x0
   0x080491a8 <+25>:    push   0x3
   0x080491aa <+27>:    push   0x2
   0x080491ac <+29>:    push   0x1
   0x080491ae <+31>:    call   0x8049166 <function>                        //ritorno dalla funzione
   0x080491b3 <+36>:    add    esp,0xc                                     //ISTRUZIONE DA SALTARE
   0x080491b6 <+39>:    mov    DWORD PTR [ebp-0x8],0x1                     //ISTRUZIONE DA SALTARE
   0x080491bd <+46>:    push   DWORD PTR [ebp-0x8]
   0x080491c0 <+49>:    lea    eax,[ebx-0x1fec]
   0x080491c6 <+55>:    push   eax
   0x080491c7 <+56>:    call   0x8049040 <printf@plt>
   0x080491cc <+61>:    add    esp,0x8
   0x080491cf <+64>:    nop
   0x080491d0 <+65>:    mov    ebx,DWORD PTR [ebp-0x4]
   0x080491d3 <+68>:    leave
   0x080491d4 <+69>:    ret
End of assembler dump.
```

> **Nota bene**: questo codice assembly l'ho generato sulla VM del corso. Nel [paper di aleph01](http://phrack.org/issues/49/14.html#article) lui fa solo +8, ma in questo caso il valore corretto è +10 perché bisogna saltare dalla <main+36> (eip originale) alla <main+46> (che va eseguita).

> **Nota bene**: il fatto che le istruzioni non abbiano mai esattamente 4 byte di distanza ma dipenda da istruzione ad istruzione è conseguenza del fatto che la memoria centrale è indirizzata al byte (non al "quadribyte").

_Domanda 2_: di quale OFFSET dobbiamo incrementare `*ret`? In `*ret` abbiamo caricato il valore del puntatore buffer1 (la "cima" dell'array)
- 5 word = 8 byte allocati (4 byte per le prime 4 celle, 4 per la quinta),
- poi abbiamo EBP salvato (altri 4 byte)
- e poi EIP
in teoria **+12**. Verifichiamo:
```
 pwndbg> p/x $ebp                        //di fatto, ebp del chiamato contiene l'indirizzo dove è contenuto ebp del chiamante
       $1 = 0xffffd23c
 pwndbg> p/x $ebp + 0x04                 //indirizzo di eip salvato (non accessibile direttamente)
       $2 = 0xffffd240
 pwndbg> p/x &buffer1 
       $3 = 0xffffd233
 pwndbg> p/x 0xffffd240 - 0xffffd233
       $4 = 0xd                          //12!
```

Se compiliamo e eseguiamo, vediamo:
```
$ ./example.out
0
```
Ha saltato `x = 1;` !

## Fase 2: shellcode (cosa inseriamo)
A questo punto ci chiediamo cosa vorremmo eseguire. La scelta è una **shell** così da poter eseguire tutti i comandi che vogliamo. Ma se il codice che stiamo exploitando non contiene alcuna chiamata alla shell, come possiamo ottenerla? Se potessimo iniettare del codice che lancia una shell, potremmo poi modificare l'EIP in modo che esegua quel codice iniettato. L'idea finale a questo punto diventa:
> **Inserire il codice che vogliamo eseguire in un buffer e sovrascrivere l'indirizzo di ritorno in modo che punti all'interno del buffer stesso**

### main
Cominciano scrivendo il codice che vogliamo eseguire, una semplice `execve` che lanci una shell:
```
metti definizione execve
```

```
void main() {
        char *name[2];

        name[0] = "/bin/sh";
        name[1] = NULL;
        execve(name[0], name, NULL);

}
```
>**Nota bene**: di seguito metterò il sorgente direttamente dal [paper di aleph01](http://phrack.org/issues/49/14.html#article). Compilando il codice sopra otterremmo un codice assembly leggermente diverso a causa delle differenze delle versioni di gcc (e non a causa delle modalità definite, che sono identiche! 32 bit, no PIE, no ASLR, ...).
> In fondo a noi interessa studiare come viene tradotto in modo da scrivere un codice **direttamente** in Assembly che replichi lo stesso comportamento. Questo verrà eseguito comunque su qualsiasi hardware costruito su piattaforma x86 che implementi la stessa ABI

```
(gdb) disassemble main
Dump of assembler code for function main:
0x8000130 <main>:       pushl  %ebp                                // function prologue: salva EBP vecchio
0x8000131 <main+1>:     movl   %esp,%ebp                           // function prologue: nuovo EBP
0x8000133 <main+3>:     subl   $0x8,%esp                           // function prologue: alloca name[2]
0x8000136 <main+6>:     movl   $0x80027b8,0xfffffff8(%ebp)         //copia l'indirizzo di "/bin/sh" ($0x80027b8) in name[0]
0x800013d <main+13>:    movl   $0x0,0xfffffffc(%ebp)               //copia NULL in name[1]
0x8000144 <main+20>:    pushl  $0x0                                // push sullo stack terzo parametro (NULL)
0x8000146 <main+22>:    leal   0xfffffff8(%ebp),%eax               /* push sullo stack secondo parametro (name):
                                                                      indirizzo di name[0] in %eax*/
0x8000149 <main+25>:    pushl  %eax                                // push sullo stack secondo parametro (name)
0x800014a <main+26>:    movl   0xfffffff8(%ebp),%eax               /* push sullo stack primo parametro (name[0]):
                                                                      contenuto di name[0] in %eax*/
0x800014d <main+29>:    pushl  %eax                                // push sullo stack primo parametro (name[0])
0x800014e <main+30>:    call   0x80002bc <__execve>                // call
0x8000153 <main+35>:    addl   $0xc,%esp
0x8000156 <main+38>:    movl   %ebp,%esp
0x8000158 <main+40>:    popl   %ebp
0x8000159 <main+41>:    ret
End of assembler dump.
```

### execve
```
(gdb) disassemble __execve
Dump of assembler code for function __execve:
0x80002bc <__execve>:   pushl  %ebp                      // function prologue     
0x80002bd <__execve+1>: movl   %esp,%ebp                 // function prologue
0x80002bf <__execve+3>: pushl  %ebx                      // function prologue (callee-saved, ricorda le calling conventions)
0x80002c0 <__execve+4>: movl   $0xb,%eax                 /* copia 11 (0xb) in %eax
                                                            11 è l'identificativo di execve nella syscall table
                                                            serve al kernel per sapere quale istruzione eseguire
                                                            (altri dettagli non ci interessano) */
0x80002c5 <__execve+9>: movl   0x8(%ebp),%ebx            // copia indirizzo di "/bin/sh" in EBX
0x80002c8 <__execve+12>: movl   0xc(%ebp),%ecx           // copia indirizzo di name[] in ECX
0x80002cb <__execve+15>: movl   0x10(%ebp),%edx          // copia indirizzo di NULL in EDX
                                                         /* questo è previso da libc: trasferisce gli argomenti della syscall
                                                            nei registri %eax, %ebx, %ecx, %edx secondo l’ABI x86.
                                                            è il modo in cui si passa in kernel mode */
0x80002ce <__execve+18>: int    $0x80                    // invocazione syscall
...                                                      // istruzioni al ritorno che non ci interessano
End of assembler dump.
```

Quindi quello che vogliamo è:
1. avere una stringa `"/bin/sh"` da qualche parte in memoria, e una word NULL all'indirizzo subito successivo (name[0] e name[1])
2. avere l'indirizzo di tale stringa (l'indirizzo di NULL tanto è quello immediatamente successivo)
3. copiare 11 ($0xb) in EAX (come in `<__execve+4>`)
4. copiare l'indirizzo dell'indirizzo di tale stringa in EBX (come in `<__execve+9>`)
5. copiare l'indirizzo di tale stringa in ECX (come in `<__execve+12>`)
6. copiare l'indirizzo della word NULL (immediatamente successiva) in EDX (come in `<__execve+15>`)
7. eseguire `int $0x80`

In estrema sintesi, vogliamo lanciare execve direttamente in Assembly.

Ma dobbiamo considerare anche come ritornare dall'invocazione in maniera pulita.

### exit

### Jump & Call

### 0 Problem



---
Fonti:

- ["Smashing the stack for fun and profit"](http://phrack.org/issues/49/14.html#article) di aleph01
- Slides e lezioni dal corso
