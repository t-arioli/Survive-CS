# Binari ELF
File che contiene tutte le info sul come l'eseguibile è organizzato in esso e su come caricarlo in memoria per l'esecuzione. Contiene inoltre dettagli sul tipo di binario (se è una liberia
o un file eseguibile vero e proprio), il suo entry point (sempre nel caso sia un eseguibile), la sua architettura e su come sono organizzati le **sections**.
## Struttura
- ELF Header: definisce il tipo di file e i confini su disco delle sezioni **Section Headers** e **Program Headers**. Leggibile con il comando:
  
  `$ readelf -h BINARY`
- Program Headers: definiscono come il file va caricato in memoria, dividono i dati in **segments** e mappano le sections logiche su di essi. I program headers descrivono come i segmenti del file ELF vanno caricati in meoria. Ogni segments può includere diverse sections.

  `$ readelf -l BINARY`
- Section Headers: definiscono le sections (quali e dove sono):
  - .init
  - .text
  - .bss
  - .data
  - *altre ignorate per semplicità*
    
    `$ readelf -S BINARY`
Descrizione completa: 


<img height=500 src="./.media/elfs1.png" />


## Creazione del processo
<img height=500 src="./.media/elfs2.png" />
