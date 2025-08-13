# Cross Site Scripting
| Parte della sezione su vulnerabilità del Web |
|------------------------------|
| Questa pagina è un approfondimento della sezione [vulnerabilità del Web](./README.md). |

**Cross Site Scripting** (**XSS**) è una vulnerabilità che permette l'iniezione di codice lato client in una pagina restituita da un server, in modo che poi questo frammento di codice diventi parte di essa. Per esempio, se una pagina (di un blog) permette l'aggiunta di un commento (in generale la POST di un testo), postando il codice:
```
<SCRIPT>
  alert('JavaScript Executed');
</SCRIPT>
```
qualsiasi altro visitatore della pagina, nel recuperarla e scaricarla sul proprio browser, eseguirà anche lo script (in questo esempio, vedendo un popup).

## Classi di vulnerabilità

### Stored XSS
Detto anche _persistent XSS_, è la categoria dell'esempio sopra: il codice malevolo è salvato come parte dell'application o dentro il DB (come per esempio post in un blog, o commento, ecc.) e viene eseguito ogni volta che la vittimi visita (quindi scarica) la pagina. Il codice non venendo _sanificato_ (più dettagli dopo) viene eseguito dal browser come parte della pagina.

### Reflected XSS
Il codice malevolo non viene salvato da nessuna parte ma viene iniettato nella pagina usando i parametri dell'URL. Passo passo:
- l'attaccante prepara un'URL contenente il codice come parametro
- il server (web server) estrae il parametro e lo integra come parte della pagina (application server) in quanto questo non viene sanificato ma usato così come è
- l'URL malevola è passata alla vittima che, cliccandola, riceve una pagina dal server con lo script integrato come parte di essa, che viene quindi eseguito sul suo browser locale
 
Esempio:
- l'attaccante si accorge di questo lato server:
  ```
  <?php
      $var = $HTTP['variable_name']; //retrieve content from request's variable
      echo $var; //print variable in the response
  ?>
  ```
  cioè che viene stampato il contenuto di un parametro della URL senza verificarlo
- inietta quindi lo script: `http://example.com/?variable_name=<script>alert('XSS');</script>`
- passando questa URL alla vittima, la pagina caricherà una variabile che sarà proprio lo script stesso, dunque venendo eseguito dal browser.

### DOM Based XSS
Simile a quello sopra, ma con una differenza nella vulnerabilità: sfrutta pagine in cui la URL (o parte di essa) vengono direttamente integrate come parte del DOM della pagina, i cosiddetti **fragment**. I fragment (identificati dal carattere #) sono parte della URL che identificano una sezione della pagina che si sta recuperando dal server. La loro particolarità è che servono solo al browser del client che invia la request, non vengono elaborati lato server. 

Esempio:
- la pagina web `http://www.example.com/test.html` contiene il seguente codice:
  ```
  <script>
     document.write("<b>Current URL</b> : " + document.baseURI);
  </script>
  ```
  quindi è una pagina che legge l'URL (o il DOM) e inietta dati nel DOM senza sanificarli
- l'attacante prepara la URL malevola: `http://www.example.com/test.html#%3Cscript%3Ealert(1)%3C/script` e la passa alla vittima
- nel cliccare, viene inviata al server la richiesta `http://www.example.com/test.html` ma poi in locale viene eseguita quella sezione sopra, che andrà ad iniettare `<script>alert(1)</script>` nella pagina stessa.
  
Il codice malevolo viene sempre e solo eseguito in locale. Si sfrutta il fatto che vengono caricati dati nella pagina stessa senza verificarli. 

## Same Origin Policy
Seppur il codice sia eseguito solo nel browser, sono possibili tramite questo tutta una serie di operazioni:
- furto dei cookie
- hijack della sessione
- manipolazione della sessione e esecuzione di transazioni faudolente
- snooping
- navigare nei Downloads

Per questo tutti i web client implementano la policy **SOP** (**Same Origin Policy**): tutto il codice lato client proveniente dall'origin A (<PROTOCOL, HOST, PORT>) deve poter accedere _solo_ ai dati provenienti dalla stessa origin A. Nella pratica però questo confine è labile.

## Filtering
Se il problema nel XSS è la possibilità di iniettare codice da un client malevole, la soluzione può essere impedire ciò. Ma non si possono impedire le POST di testo. Allora una soluzione può essere _**whitelistare**_ solo i caratteri di testo puro. Ma così limitiamo il potere espressivo, potrebbero servire i caratteri `>`, `<` e `/`, e permettendo questi si permette di conseguenza la possibilità di iniettare `<script>...</script>`.

Si potrebbe allora _**blacklistare**_ la parola `<script>` ma avremmo diversi problemi:
1. perderemmo una possibilità espressiva dell'HTML
2. sarebbe inutile, perché anche i tag `<frame>`, `<iframe>` e `<applet>` permettono l'esecuzione di codice lato client.

Blacklistarli tutti? Comunque sarebbe ancora possibile scrivere:
```
<!-- source non esiste, onerror eseguito sempre -->
<img src="/doesnotexist" onerror="alert('JS!');">
```
```
<!-- eseguito al caricamento dell elemento nel DOM (sempre) --> 
<svg onload=alert('JS Executed');>
```
Blacklistare anche questi? Limiterebbe sempre di più il potere espressivo, e non servirebbe:
```
<IFRAME SRC="javascript:alert('JavaScript Executed');">
```
```
<a href="javascript:alert('JS Executed');">click here!</a>
```
Blacklistare la parola `javascript:`? Però
```
<IFRAME SRC="javas
cript:alert('JavaScript Executed');">
```
viene comunque eseguito dai browsers, in quanto questi normalizzano il codice ignorando i caratteri <CF> (`\r`) e <LR> (`\n`), eseguendo quindi il codice sopra. Supponiamo di blacklistare anche questi: avremmo comunque
```
<IFRAME SRC="javasc&#09;ript:alert('JavaScript Executed');">
```
`&#09;` rappresenta il carattere <TAB> in HTML (che come detto sopra per <CF> e <LR>, viene ignorato). Questi caratteri ignorati dai browser (nell'esecuzione di scripts) vengono chiamati **null entities**.

Immaginiamo di filtrare anche queste: alcuni (vecchi) browser permettono l'esecuzione di JavaScript all'interno di `&{ };`:
```
<IMG SRC="&{alert('JavaScript Executed')};">
```
è una funzionalità specifica di questi browsers. Immaginando allora di filtrare anche `&{`, allora rendiamo eseguibile:
```
<!-- &{ viene rimosso -->
<IFRAME SRC="java&{script{alert('JavaScript Executed')};">
```
dunque il filtro stesso introduce una possibilità di scripting in più. E ancora comunque sono possibili:
```
<style TYPE="text/javascript"> … </style>
```
```
<P STYLE="left:expression(eval('alert(\'JavaScriptExecuted\');window.close()'))">
```
e anche filtrando `text/javascript` e `STYLE` (parola di senso compiuto! limiti l'espresssività) avremmo
```
<STYLE type=text/css>
  <!-- importando il CSS importi i caratteri filtrati -->
  @import url(http://server/very_bad.css);
  @import url(javascript:alert('JavaScript Executed'));
</STYLE>
```

**Ricapitolando**:
- **whitelisting**: possibile ma limita le funzionalità della pagina
- **blacklisting**: non possibile
- **escaping**: la soluzione migliore. Sostituendo `<` con `&lt,`, `>` con `&gt;` o anche `&` con `&amp,` possiamo **sanificare** il testo.

## Content Security Policy
Policy definita dal W3C, è un insieme di specifiche, nella forma di headers HTTP, inviate dal server al client nel momento della GET di una pagina, che definiscono da quali origins (e solo quelle) possono provenire gli script .js che si possono eseguire. Esempio:
- il server implementa la policy di poter eseguire solo scripts provenienti da `https://apis.google.com/`
  `Content-Security-Policy: script-src 'self' https://apis.google.com`
- l'attaccante prova ad iniettare un XSS permanenente: `<script src="http://evil.com/evil.js" />`
- quando la vittima scarica la pagina iniettata
  ```
  <html>
      ...
      <script src="http://evil.com/evil.js" />
  </html>
  ```
  lo script viene bloccato perché non rispetta la policy:
  ```
  Refused to load the script 'http://evil.com/evil.js' because it violates
  the following Content Security Policy directive: "script-src 'self'
  https://apis.google.com".
  ```
Alcune direttive:
- `script-src` carica il codice proveniente solo dalle origin definite
- `form-action` lista gli endpoint verso i quali si può fare una POST
- `frame-ancestors` lista gli endpoint da cui possono essere incorporati i frame nella pagina
- `img-src` definisce le origini per le immagini
- `style-src` per i CSS
- [altre policies](https://www.w3.org/TR/CSP2/#directives)
  
L'implementazione dell'interpretazione corretta delle CSPs spetta ai browser. La Content Security Policy (CSP) non ha però successo perché è un insieme di compromessi: alcune politiche troppo rigide rompono le funzionalità, altre troppo permissive possono essere bypassate. Inoltre scrivere e aggiornare le policy è un processo manuale, le pagine moderne caricano molte risorse che cambiano nel tempo e le estensioni del browser possono introdurre nuovo codice.

---
Fonti:
- Slides e lezioni dal corso
