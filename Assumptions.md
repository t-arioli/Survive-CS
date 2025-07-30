# Assunzioni del corso
Questi concetti si applicano ovunque (qualsiasi architettura, qualsiasi OS, qualsiasi tipo di eseguibile) con differenze in base al caso.
Per questo corso, le assunzioni sono:

### Tipo di eseguibile
File ELF 

### Sistema operativo
Linux 2.6 (2003) (pre ASLR)

### Architettura
x86 32 bit (1985, Intel 80386) e, in alcuni casi, x86 64 bit (2003, AMD Opteron)

# Come simulare queste assunzioni

### Disabilitazione ASLR
Da Linux 2.6.20 è attivo di default, disattivabile editando il file `/proc/sys/kernel/randomize_va_space` (contiene solo un valore numerico, o 0
o 1 o 2, settare a 0).

### Compilazione 
Compilare i binary come segue: 

`gcc -O0` compila con nessuna ottimizzazione

`-mpreferred-stack-boundary=2` imposta il confine di allineamento dello stack a 4 byte (invece che i 16 moderni)
    
`-ggdb` include debug info per gdb
    
`-march=i386 -m32` compila il codice per arch. x86 e in 32bit 

`-fno-stack-protector` disattiva stack canaries

`-no-pie` disattiva Position Independent Executable

`-z execstack` rende eseguibile codice sullo stack

`source.c -o executable.o`

In una riga: `gcc -O0 -mpreferred-stack-boundary=2 -ggdb -march=i386 -m32 -fno-stack-protector -no-pie -z execstack source.c -o executable.o`

