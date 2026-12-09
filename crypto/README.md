# Crittografia
| [Torna su](/README.md)|
|------------------------------|

Lo studio delle tecniche che permettono una comunicazione e una conservazione dei dati sicure in presenza di attaccanti. 

Definiamo **cryptosystem** (crittosistema) un sistema che prende in input un testo in chiaro (**plaintext**) e usando una funzione reversibile che prende in input (anche) una **chiave**, lo trasforma in uno testo cifrato (**ciphertext**) da cui è sempre possibile recuperare il testo originale soddisfatte le giuste condizioni.

In termini più matematici, siano  $$P = {\lbrace 0,1 \rbrace}^l , C = {\lbrace 0,1 \rbrace}^m , K = {\lbrace 0,1\rbrace}^k$$ 
con l, m, k lunghezza di ptx, ctx e key:
- $$E(p,k) : P x K \to C$$ è una funzione (**encryption function**) definita sugli insiemi di plaintexts e keys e che ha come codominio l'insieme dei ciphertexts C. P è l'insieme di tutti i possibili testi in chiaro, C è l'insieme di tutti i possibili testi cifrati e K è l'insieme detto **spazio di chiavi**. 
- $$D(p,k) : C x K \to P$$ è una (**decryption function**) definita sugli insiemi di ciphertexts e keys e che ha come codominio l'insieme dei plaintexts P.
> La definizione vale per qualsiasi insieme P, C, K ma dato che qualsiasi alfabeto può essere rappresentato come binario considero solo questa per semplicità, tanto non cambia nulla
  
Il crittosistema è corretto se per ogni testo appartenente a P, ci serve una coppia di chiavi k1 e k2 appartenenti a K tali che sia vera: $$D(E(ptx, k1), k2) = ptx$$


Il crittosistema deve possedere queste proprietà:
- **Confidenzialità**: il diritto di accedere ai dati, riservato a sole entità scelte.
- **Integrità**: l'impossibilità di modificare i dati senza così invalidarli.
- **Autenticità**: i dati e la loro origine sono certificati.
- **Non ripudiabilità** dei dati creati.

## Crittografia simmetrica
La chiave è unica per cifrare e decifrare

### Confidenzialità
Impedire a chiunque non autorizzato di essere in grado di comprendere i dati cifrati. 

Nel modello di attacco, un attaccante può infatti recuperare questi (**eavesdrop**, origliare), conoscere un sottoinsieme di testi in chiaro (**chosen plaintext attack**), manomettere i dati e osservare le reazioni di un’entità in grado di decifrare. Vogliamo un cifrario perfettamente sicuro, cioè il cui testo cifrato ctx non dia alcuna informazione su quale possa essere il testo in chiaro ptx.

| Principi di Kerchoff |
|-----------------------|
| 1. è praticamente, se non matematicamente (praticamente < matematicamente) inviolabile. |
| 2. **la sicurezza sta nella segretezza della sua chiave, non nella segretezza del suo algoritmo.** |
| 3. la chiave deve poter essere cambiata e comunicata facilmente |
| 4. il sistema deve essere utilizzabile da non esperti |
| 5. il sistema deve essere portabile |
| 6. il sistema deve essere facile da usare |

| Teorema di Shannon |
|---------------------|
| Qualsiasi cifrario simmetrico $$<P,K,C,E,D>$$ con \|P\| = \|K\| = \|C\| è perfettamente sicuro se e solo se: <br> - ogni chiave è usata con probabilità $$\frac{1}{\|K\|}$$ <br> - per ogni coppia (ptx, ctx) esiste una e una sola chiave tale che $$E(ptx, k) = ctx$$ (e di conseguenza $$D(ctx, k) = ptx$$) |

> [Vedi sezione **"Teoria dell'informazione"**](./InformationTheory.md)

| Congettura di Nash |
|---|
| Consideriamo un cifrario con una chiave finita di lunghezza 𝜆 bit. Se le parti della chiave interagiscono in modo complesso nella determinazione dei loro effetti sul ciphertext, allora lo sforzo dell’attaccante per rompere il cifrario è dell’ordine di O(2^𝜆), mentre il proprietario della chiave impiega un effort di O(λ^2) per cifrare/decifrare. Per valori grandi di 𝜆 la differenza nello sforzo computazionale rende l'attacco impraticabile. |

Per risolvere il cifrario devi per forza aver risolto un problema complesso in maniera efficiente (non a caso).

Costruire quindi un crittosistema (cifrario) tale che un attacco di successo implica aver risolto un problema computazionalmente complesso (equazioni non lineari, fattorizzazioni, logaritmi discreti, ...). Il processo per provare la sicurezza di un sistema è:
- Definire un attaccante _ideale_ cioè con il massimo possibile delle risorse (punto di partenza del modello)
- Una volta definito il modello in modo che l'attaccante ideale non possa violarlo se non conoscendo la chiave, basare la sicurezza (della chiave) su un problema noto intrattabile 
- Dimostrare che se un attaccante non ideale riuscisse a violare il sistema implicherebbe che abbia risolto quel problema intrattabile. L'attaccante lo rappresentiamo con una funzione polinomiale (non è ideale).

### Cryptographically Safe Pseudorandom Number Generators (CSPRNG)
Concentriamoci sulla chiave. Vogliamo funzioni generatrici di numeri pseudocasuali crittograficamente sicure
> **Cifrario di Vernam**: `ctx = ptx XOR key`
>

> Ipotesi:
> - vogliamo usare una chiave finita per il cifrario di Vernam, con k lunga quanto ptx
> - l'attaccante può fare solo computazioni polinomiali poly(i)
>

Generiamo k con una **funzione deterministica PRNG**: $${\lbrace 0,1 \rbrace}^i  \to  {\lbrace 0,1 \rbrace}^{(i+j)}$$ il cui output _non può essere distinto_ da un campionamento causale uniforme su $${\lbrace 0,1\rbrace}^{(i+j)}$$ in O(poly(i)) (cioè l'ouput di una funzione scelta a caso). j è l'elasticità (**stretch**).

Non è possibile **provare** che una funzione sia CSPRNG, in quanto implicherebbe aver provato $$P \neq NP$$ . È possibile costruirle però in pratica partendo da un altro blocco: le **PseudoRandom Permutations** (PRP).

| Random Function |
|--|
| Consideriamo un insieme di funzioni $${ f:{\lbrace0,1\rbrace}^{in} \to {\lbrace0,1\rbrace}^{out} }$$ (in, out interi). Ogni funzione è una tabella con $$2^{in}$$ righe e ogni riga ha out valori. Il numero totale di funzioni è #F = $${2^{out}}^{2^{in}}$$ |
> **Campionamento**: scegliere una funzione tra quelle nell'insieme F
>

| PseudoRandom Functions |
|---|
| Una funzione $$prf_{seed} : {\lbrace0,1\rbrace}^{in} \to {\lbrace0,1\rbrace}^{out}$$ che prende un input e un seed di l bits (**parametrizzata da un seed**: il seed determina la funzione, quindi diversi seed producono diverse funzioni. Da un seed si possono calcolare tutti i possibili valori in output della funzione). È impossibile distinguerla da una funzione campionata da un insieme di funzioni random. |

**PseudoRandom Permutations**: PRF ma biiettiva (quindi anche in = out). Da un input genera un output della stessa size. Come sopra è determinata dal seed (che ormai possiamo chiamare **chiave**). Le PRP vengono chiamate anche **blocchi**.

Nessuna PRP formalmente provata esiste, in quanto (ancora) implicherebbe $$P \neq NP$$. La costruzione tipica quindi è la seguente:
- si parte da un piccola funzione booleana iniettiva con un input e una chiave (seed)
- si ricomputa questa funzione sull'output del punto precedente + chiave tot. volte (**funzione iterativa**)

Un **cifrario a blocchi** (cifrario basato sui blocchi, vedi sopra) è considerato rotto se, in meno di $$2^i$$ operazioni (i = lunghezza della chiave) è possibile:
- derivare l'input dall'output senza chiave
- derivare la chiave
- identificare non uniformità nell'ouput (noti ripetezioni/correlazioni con l'input)
La scelta di i (quanto è lunga la chiave) è per rendere 2^i tentativi uno sforzo non sostenibile.

### Implementazioni di cifrari a blocchi

- [**Data Encryption Standard**](./crypto/DES.md)
- [**Advanced Encryption Standard**](./crypto/AES.md)

### Modalità di cifratura
In che modo vengono applicati ripetutamente i cifrari a blocchi. Il concetto è splittare il plaintext e applicare il cifrario a blocchi a solo queste parti per poi ricombinare il risultato nel ctx.

**Electronic CodeBook (ECB)**: la prima modalità, la più semplice: splitti ptx, cifri in parallelo e concateni i vari ctx. Enc è una PRP. 

<img width=500 src="/.media/ecb.png" />

**CounTeR Mode (CTR)**: encripta la chiave e poi XOR con ptx. Enc sempre PRP, quindi la parte nel box è un PRNG.   

<img width=500 src="/.media/ctr.png" />

Le due modalità precedenti sono sensibili al **Chosen Plaintext Attack** (CPA) essendo la cifratura deterministica (stesso ptx -> stesso ctx). Le possibili soluzioni a questo problema sono 2:
- Rekeying o **Symmetric ratchering**: per ogni blocco cambi la chiave (n chiavi distinte, ogni chiave generata dalla precedente).

  <img width=500 src="/.media/ratchering.png" />

- Randomizzare la cifratura, aggiungendo casualità al blocco. Un modo è usare il **NOnce**, un numero pubblico scelto come numero iniziale una tantum come punto di partenza del CTR.

  <img width=500 src="/.media/nonce-ctr.png" />

### Integrità
Fin'ora abbiamo visto come ottenere la confidenzialità dei dati, ma cambiare un testo cifrato comporta a cambiamenti prevedibili anche nel testo in chiaro originale: modificando ctx, da esso si può ottenere un ptx valido (valido $$\neq$$ sensato) (**decryption attacks**). Per risolvere questo problema o si disegnano meccanismo di cifratura che garantiscano la non modificabilità del testo cifrato ('o fai te? davvero complicato) oppure si introducono dei meccanismi che garantiscano l'**integrità dei dati**.

### Message Authentication Codes (MAC)
Una sorta di tag che certifica che il messaggio non è stato alterato. Garantisce la non alterazione (ma non garantisce nulla sull'autenticazione, dice solo "è come uscito dal cifrario"). È composto da una coppia di funzioni:
- `Compute_Tag(string, key)` ritorna un tag per la stringa in input
- `Verify_Tag(string, tag, key)` ritorna true o false

Il modello dell'attacante ideale è il seguente:
- conosce qualsiasi coppia <messaggio, tag> che vuole
- non può forgiare un tag valido per un messaggio che non conosce, né può combinare tag esistenti per ottenere tag validi su messaggi inesistenti

L'entità che crea tag (implementa `Compute_tag()`) e l'entità che li verifica (implementa `Verify_Tag()`) devono conoscere la stessa chiave (banale). Inoltre, per garantire la proprietà di **non ripudiabilità** il tag emesso dal verificatore è anche esso un tag valido. 

Un MAC si costruisce con una **Cyper Block Chaining (CBC)** in cui l'output di ogni blocco è XOR con ptx e mandato in input al blocco successivo.

<img width=500 src="/.media/cbc.png" />

> Il CBC-MAC è sicuro solo per messaggi senza prefisso. Infatti è possibile, avendo il MAC di un messaggio M0 e il MAC di un messaggio M1, costruire un MAC valido: MAC-M0 XOR (primo blocco del MAC-M1) e otteniamo un MAC di un messaggio che ha M0 con prefisso e il primo pezzo di M1 in coda. È un tag valido per un messaggio eventualmente costruito proprio così. La soluzione è usare una lunghezza fissa di blocchi.
>

Usi pratici del MAC sono:
- [HTTP Cookies](../web-vulnerabilities/README.md#cookies): il server computa `Compute_Tag(cookie, k)` e salva <cookie, tag> per verificarlo ad ogni HTTP Request che riceve
- [SYN Cookies](../network-security/NetworkProtocolAttacks.md#syn-flood)
- [TOTP/HOTP](./Authentication.md#tokens)

### Hash
`Verify_Tag(string, tag, key)` richiede l'intera string, quindi l'intero file. Sarebbe bello avere stringhe corte e di lunghezza fissa indipendentemente dalla dimensioni del file che rappresentano il file stesso. 

Questo è uno scenario ideale ma ci si può avvicinare usando una **funzione di hash** $$H:{\lbrace0,1\rbrace}* \to {\lbrace0,1\rbrace}^l$$ in cui i seguenti problemi sono computazionalmente complessi:
- dato $$d = H(s)$$, trovare s (immagine forte)
- dati $$d = H(s)$$ e $$s$$, trovare $$r \neq s$$ tale che $$H(r) = H(s)$$ (immagine debole)
- trovare $$r,s$$ con $$r \neq s$$ tali che $$H(r) = H(s)$$ (collisione)

L'output d è chiamato **digest**.

Implementazioni:
- [**SHA**](./crypto/SHA.md)
- [**MD-5**](./crypto/MD5.md)

A questo punto possiamo costruire i MAC usando gli hash dei file (il risultato sono gli **HMAC**).

## Crittografia asimmetrica
A questo punto vorremmo degli strumenti per una comunicazione sicura su un canale pubblico (non sicuro). 

Il problema è potersi scambiare dei segreti su questo canale, quindi cambiamo il modello di attacco: invece di concentrarci su modelli di attacco brute-force visti fin'ora (enumerare tutte le possibili chiavi) ora il modello d'attacco si basa su ascoltare la conversazione sul canale pubblico, senza poterla alterare, per recuperare il secret. Quindi l'attaccante deve risolvere altri problemi (come ad esempio, fattorizzare dei numeri) per poter recuperarlo (goal finale).

### Key Agreement
Stabilire segreti condivisi (di solito una chiave simmetrica segreta) costruiti su uno scambio di chiavi in un canale pubblico.
- [Scambio di chiavi di **Diffie-Hellman**](./crypto/DiffieHellman.md)

### Public Key Encryption
I dati vengono cifrati usando una coppia di chiavi: una chiave per la cifratura (**chiave pubblica**) e un'altra per la decifratura (**chiave privata**). Tutti possono cifrare ma solo il destinatario può decifrare. Le due chiavi non sono correlate.

Implementazioni:
- [**RSA**](./crypto/RSA.md)
- [**Sistema di cifratura di El Gamal**](./crypto/ElGamal.md)

### Sistemi di cifratura ibridi
La cifratura asimmetrica è molto inefficiente in termini temporali. Si preferisce quindi un sistema ibrido:
- i data vengono cifrati con una chiave simmetrica causale
- la chiave simmetrica casuale viene cifrata asimmetricamente con la chiave pubblica del destinatario.

<img width=500 src="/.media/hybrid.png" />

### Firme digitali
Dobbiamo avere la garanzia che la chiave pubblica del destinatario sia _effettivamente di quel destinatario_. Vorremmo quindi verificare l'autenticità di essa senza un pre accordo (dato che ci serve subito prima di stabilire una connessione sicura). Le **firme digitali** certificano questo e non possono essere ripudiate.

Di base è il meccanismo inverso della crittografia a chiave pubblica: una chiave per cifrare (**chiave privata**) e una chiave per decifrare (**chiave pubblica**). Tutti possono decifrare la firma (con la chiave pubblica) ma solo il proprietario può costruirla.

Usata per validare (l'hash dei) documenti o l'accesso di utenti (invece che la password si richiede allo user di firmare una stringa casuale).

Implementazioni:
- [**RSA**](./crypto/RSA.md)
- [**Sistema di cifratura di El Gamal**](./crypto/ElGamal.md)

### Certificati digitali
La firma deve essere assegnata al corretto utente. L'autenticità della chiave pubblica (firma digitale) è garantita da un'altra firma: quella di un certificato emesso da una **Certificate Authority**, un'ente di terze parti che valida i soggetti.

<img width=500 src="/.media/ca.png" />

---
Fonti:
- Slides e lezioni del corso
- ["Why does CBC-MAC need prefix-free inputs to be a good PRF?"](https://crypto.stackexchange.com/questions/11439/why-does-cbc-mac-need-prefix-free-inputs-to-be-a-good-prf#:~:text=Because%20CBC%2DMAC%20with%20inputs,domain%20is%20not%20prefix%2Dfree)
