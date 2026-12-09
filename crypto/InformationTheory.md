# Teoria dell'Informazione

Cos'è la teoria dell'informazione di Shannon?
* Il modo di Shannon [3] per inquadrare matematicamente la comunicazione
* Un modo per quantificare l'informazione
* Inquadrare quantitativamente la “fortuna” (luck) e l'“indovinare” (guessing)[cite: 1]

Concetti base:

`Sorgente di informazione` $\rightarrow$ `Codificatore (Encoder)` $\rightarrow$ `Canale` $\rightarrow$ `Decodificatore (Decoder)` $\rightarrow$ `Destinazione dell'informazione`

* Una comunicazione avviene tra due estremi:
  * **mittente:** composto da una sorgente di informazione e da un codificatore
  * **destinatario:** composto da una destinazione dell'informazione e da un decodificatore
* L'informazione viene trasportata da un canale sotto forma di una sequenza di simboli appartenenti a un alfabeto finito[cite: 2]

**Perdere incertezza = Acquisire informazione**

* Il destinatario riceve informazioni solo attraverso il canale
  * sarà incerto su quale sarà il simbolo successivo, finché il simbolo non arriva
  * pertanto modelliamo il mittente come una variabile casuale (v.c.)
* L'acquisizione di informazioni è modellata come il venire a conoscenza dell'esito di una variabile aleatoria $X$
  * la quantità di informazione dipende dalla distribuzione di $X$
  * intuitivamente: più $X$ è vicina a una distribuzione uniforme, maggiore è la quantità di informazione che ottengo conoscendone un esito
* La codifica mappa ogni esito come una sequenza finita di simboli
  * Dovrebbero essere necessari più simboli quando viene inviata una maggiore quantità di informazione[cite: 3]

Misurare l'incertezza: Entropia
* Misura non negativa dell'incertezza
* Combinare le incertezze dovrebbe corrispondere a sommare le entropie

### Definizione
* Sia $X$ una v.c. discreta con $n$ esiti in $\{x_0, \dots, x_{n-1}\}$ con $Pr(X = x_i) = p_i$ per ogni $0 \le i \le n$
* L'entropia di $X$ è $H(X) = \sum_{i=0}^{n-1} -p_i \log_b(p_i)$
* L'unità di misura dell'entropia dipende dalla base $b$ del logaritmo: il caso tipico per $b=2$ sono i bit[cite: 4]

#### Esempio:
$X$: Parola di 6 lettere uniformemente casuale
* $X$ è una sequenza di 6 lettere uniformemente casuali ($26^6 \approx 3.1 \cdot 10^7$) *(nota: nella fonte è riportato $6^{26}$)*
* $H(X) \approx \sum_{i=0}^{3.1 \cdot 10^7} -\frac{1}{3.1 \cdot 10^7} \log_b\left(\frac{1}{3.1 \cdot 10^7}\right) \approx 28.2b$

$X$ è una scelta uniforme tra le parole inglesi di 6 lettere
* $H(X) \approx \sum_{i=0}^{6300} -\frac{1}{6300} \log_b\left(\frac{1}{6300}\right) \approx 12.6b$[cite: 5]

## Teorema della codifica senza rumore di Shannon

### Enunciato (informale)
È possibile codificare gli esiti $n$ di variabili casuali indipendenti e identicamente distribuite (i.i.d.), ciascuna con entropia $H(X)$, in non meno di $nH(X)$ bit per esito. Se vengono utilizzati $< nH(X)$ bit, parte dell'informazione andrà persa.

### Conseguenze
* La compressione arbitraria di stringhe di bit è impossibile senza perdita di dati
* Gli hash crittografici devono necessariamente scartare parte dell'informazione
* Indovinare un'informazione (= un esito di $X$) è difficile almeno quanto indovinare una stringa di bit lunga $H(X)$ bit
  * trascurando per un momento lo sforzo necessario per decodificare il tentativo[cite: 6]

## Min-Entropia

### Una discrepanza pratica
È possibile avere distribuzioni diverse con le stesse entropie.

### Cogliere i frutti più bassi (sfruttare gli esiti più probabili)
* Definiamo la min-entropia di $X$ come $H_{\infty}(X) = -\log(\max_i p_i)$
* Intuitivamente: è l'entropia di una v.c. con distribuzione uniforme, in cui la probabilità di ogni esito è $(\max_i p_i)$
* Indovinare l'esito più comune di $X$ è difficile almeno quanto indovinare una stringa di bit lunga $H_{\infty}(X)$ bit[cite: 7]

## Esempio

### Una v.a. molto sbilanciata (biased)
Consideriamo $X$:
$$X = \begin{cases} 0^{128} & \text{con } Pr = \frac{1}{2} \\ a, \, a \in 1\{0, 1\}^{127} & \text{con } Pr = \frac{1}{2^{128}} \end{cases}$$

### Intuizione e quantificazione
* Prevedere un esito non dovrebbe essere troppo difficile: basta dire $0^{128}$
* $H(X) = \frac{1}{2}\left(-\log_2\left(\frac{1}{2}\right)\right) + 2^{127}\frac{1}{2^{128}}\left(-\log_2\left(\frac{1}{2^{128}}\right)\right) = 64.5b$
* $H_{\infty}(X) = -\log_2\left(\frac{1}{2}\right) = 1b$
* La min-entropia ci dice che indovinare l'output più comune è difficile quanto indovinare una stringa di un singolo bit[cite: 8]
