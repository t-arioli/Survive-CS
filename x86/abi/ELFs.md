# Binari ELF

| Parte della sezione su ABI |
|------------------------------|
| Questa pagina è un approfondimento della sezione [x86 Application Binary Interface](../x86_ABI.md). |

> **Prerequisiti**
>
> [Assunzioni del corso](/Assumptions.md)
>
> [ABI](../x86_ABI.md)

File che contiene tutte le info sul come l'eseguibile è organizzato in esso e su come caricarlo in memoria per l'esecuzione. Contiene inoltre dettagli sul tipo di binario (se è una liberia
o un file eseguibile vero e proprio), il suo entry point (sempre nel caso sia un eseguibile), la sua architettura e su come sono organizzati le **sections**.

- **Section**: sezione a livello logico (vedi dopo)
- **Segment**: sezione del file in senso fisico, da caricare a runtime dal disco alla memoria.
  
## Struttura
- **ELF Header**: definisce il tipo di file e i confini su disco delle sezioni **Section Headers** e **Program Headers**. Leggibile con il comando:
  
  `$ readelf -h BINARY`
- **Program Header**s: definiscono come il file va caricato in memoria, dividono i dati in **segments** (organizzazione fisica) e mappano le sections logiche su di essi. I program headers descrivono come i segments del file ELF vanno caricati in memoria a runtime. Ogni segments può includere diverse sections.

  `$ readelf -l BINARY`
- **Section Headers**: definiscono le sections (quali e dove sono):
  - **.init**: istruzioni eseguibili che inizializzano il processo.
  - **.text**: istruzioni eseguibili del programma, sono la traduzione del codice sorgente vero e proprio. Questa sezione è marcata read-only e ogni tentativo di modifica porta a _segmentation fault_.
    Contiene tutte le funzioni e infine il `main()`. L'entry point a runtime punta all'inizio di questa sezione. 
  - .**bss**: variabili statiche globali non inizializzate.
  - **.data**: variabili statiche globali inizalizzate.
  - .plt: Procedure Linkage Table, usata per linking di librerie esterne.
  - .rodata: read-only, contiene dati non modificabili (es. variabili dichiarate `const`).
  - .debug: contiene informazioni per il debugging.
  - .got: Global Offset Table
    
    `$ readelf -S BINARY`
    
Descrizione completa: `$ man elf`


<img height=500 src="/.media/elfs1.png" />


## Creazione del processo
Quando un processo viene lanciato, gli viene assegnato uno spazio di indirizzi virtuale e su di esso vengono mappate le varie sections. I section headers specificano proprio quale section va mappata in quale range di indirizzi virtuali. 

Il kernel crea lo spazio di indirizzi virtuali e chiama prima il _loader_, poi il _linker_ per caricare i segments nel posto giusto definito dalle relative sections e in base ai program headers. Infine configura **stack**, **heap** e salta all'entry point.

> Lo spazio di indirizzi virtuali va da 0x08048000 (basso) a 0xC0000000 (alto).
> Nelle versioni moderne di Linux questo spazio è randomizzato dall'ASLR.
> Date le [**assunzioni del corso**](/Assumptions.md) del corso per noi rimane fisso.

<img height=500 src="/.media/elfs2.png" />

<img height=500 src="/.media/elfs3.png" />

---
Fonti: 
- Slides e lezioni del corso
- [Manuale di Linux sui file ELF](https://man7.org/linux/man-pages/man5/elf.5.html)
- ["Smashing the stack for fun and profit"](http://phrack.org/issues/49/14.html#article)
