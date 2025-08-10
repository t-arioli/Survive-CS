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
- Usare funzioni sicure della standard library: `strncpy`, `strncat`...
- Usare funzioni sicure BSD: `strlcpy`, `strlcat`...
- Usare linguaggi con gestione della memoria dinamica: Java, ...

## Difese a livello di compilatore
- Usare warnings
- Abilitare riordino causale delle variabili sullo stack: `-fstack-protector`
- 

## Difese a livello di sistema operativo

