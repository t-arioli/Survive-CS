# Debugging in x86
| [Torna su](/x86)|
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

Opzioni:
- `-x` tutti gli headers.
- `-d` disassembla 
- `-M intel` sintassi Intel (di default è AT&T)

## ReadELF

## GDB
Debugger di GNU. 

`gdb BINARIO`

- gdb> run
- gdb> start
- gdb> break / br 
- gdb> ni / next 4
- gdb> si
- gdb> finish
- gdb> continue
- gdb> info register / frame / file
- comandi per il calcolo
- gdb> print
- gdb> disassemble
- 

~/.gdbinit
(slide 74)

strace / ltrace 
(slide 77-78)

## PwnDBG

## dmesg

---
Fonti:

https://man7.org/linux/man-pages/man1/objdump.1.html

http://www.gnu.org/software/gdb/

https://github.com/pwndbg/pwndbg
