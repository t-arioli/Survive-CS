# SQL Injection
| Parte della sezione su vulnerabilità del Web |
|------------------------------|
| Questa pagina è un approfondimento della sezione [vulnerabilità del Web](./README.md). |

**SQL Injection** è una vulnerabilità che permette di modificare il comportamento di una query SQL laddove i parametri inviati al server vengano inseriti _direttamente_ nella query, lasciando aperta la possibilità dunque di inserire anche **caratteri di controllo** in essa.

## Casi ed esempi
### Login
Consideriamo il classico esempio di una FORM per il login:  

<img width=500 src="/.media/sqli1.png" />

il codice lato server è il seguente:
```
public void onLogon(Field txtUser, Field txtPassword) {
    SqlCommand cmd = new SqlCommand(String.Format(
        "SELECT * FROM User
        WHERE username='{0}'
        AND password='{1}';", txtUser.Text, txtPassword.Text));
    SqlDataReader reader = cmd.ExecuteReader();
    if(reader.HasRows())
        IssueAuthenticationTicket();
    else
        RedirectToErrorPage();
}
```
quindi i dati contenuti nei campi della FORM (txtUser.text e txtPassword.text) vengono inseriti direttamente nell'esecutore delle query al DB. La query che viene costruita e lanciata sarà quindi (ad esempio) `SELECT * FROM Users WHERE username='user' AND password='p4ssw0rd';`

Cosa succede però se nella FORM si inseriscono i campi "user';--" e ""? La query costruita sarà `SELECT * FROM Users WHERE username='user',--' AND password='';` commentando la condizione sulla password e recuperando i dati inserendo solo il nome utente! E dato che il metodo `IssueAuthenticationTicket();` viene chiamato solo se la query ha restituito qualcosa, abbiamo fatto un login senza password. 

Ancora, si portrebbe eseguire la query con i campi "' OR '1'='1';--" e "" in modo da generare la query `SELECT * FROM Users WHERE username='' OR '1'='1';--' AND password='';` (che è sempre vera) e loggarsi senza nemmeno conoscere lo username. 

### Recupero risultati
Partendo dall'esempio appena sopra, possiamo estenderlo a tutti i casi in cui abbiamo una query SQL senza filtri sui parametri: se consideriamo ad esempio `SELECT name, phone, address FROM Users WHERE Id=’userinput’;`, fornendo come userinput "' OR '1'='1';--" otteniamo la query `SELECT name, phone, address FROM Users WHERE Id=’’ or ‘1’=’1’;--’;` che ci fornisce tutti i dati della tabella Users.

Ancora, possiamo fornire come userinput un'altra query sfruttando l'operazione di UNION: `SELECT name, phone, address FROM Users WHERE Id=‘’ UNION ALL SELECT name,creditCardNumber,CCV2 from CreditCardTable;--’;` e recuperando così il contenuto di un'altra tabella!

> **Nota bene**: ricorda che l'operazione di UNION è permessa solo se le due tabelle hanno **lo stesso numero di colonne con attributi dello stesso tipo**, in quanto il risultato è una tabella sempre con lo stesso numero di colonne e con gli attributi di ogni istanza ottenuti dall'unione dei due attributi uniti (non puoi unire "cose diverse tra loro"). Quindi l'attaccante deve conoscere (o indovinare) la struttura della tabella da unire.
>

### Inserts
Prendiamo come esempio un'app per l'inserimento dei risultati degli esami:
```
CREATE TABLE users (
        id INTEGER ,
        user VARCHAR(128),
        password VARCHAR(128),
        result VARCHAR,
        PRIMARY KEY (id)
)

CREATE TABLE results (
        id INTEGER ,
        username VARCHAR(128),
        grade VARCHAR,
        PRIMARY KEY (id)
)
```
Tramite la INSERT possiamo alterare i dati: `INSERT INTO results VALUES (NULL, 'user', '30L')--', '18')`, o anche dati multipli: `INSERT INTO results VALUES (NULL, 'user1', '30L'),(NULL, 'user2', '30L') --', '18') `, o ancora fare subqueries salvando il risultato dentro la tabella results in modo da recuperare poi il risultato laddove l'app esponga il contenuto della tabella per motivi applicativi (in questo esempio, l'elenco dei risultati degli esami): `INSERT INTO results VALUES (NULL, 'user1',(SELECT password from USERS where user='admin'))--','18')`.

Quest'ultimo esempio in particolare rientra nella categoria delle blind injenctions.

### Blind injections
Molte query non restiuiscono un risultato (vedi gli esempi della Login o delle Inserts), quindi un attaccante non è in grado di ottenre direttamente i risultati che cerca (sempre tornando all'esmepio delle Inserts). Con blind injenctions si intendono proprio delle SQL injenctions in cui il risultato non viene fornito, ma dal **comportamento** assunto dall'applicazione si possono dedurre i risultati. Il risultato quindi è dedotto, non estratto.

## Soluzioni
### Filtering
Partiamo dal filtering:
- whitelisting: potremmo permettere solo caratteri alfanumerici e '.'. Ma se prendiamo l'esempio della login, questo impedisce di avere password complesse con caratteri speciali. Non è una soluzione percorribile
- blacklisting ed escape: sicuramente possiamo blacklistare `',--` alla fine, ma come possiamo filtrare AND, OR, e =? Sono tutti sostituibili con &&, ||, like, ~, ... e questi caratteri speciali, come detto sopra, servono.

Il filtering introdotto in alcuni casi sicuramente contribuisce a mitigare queste vulnerabilità, ma da solo non è sufficiente.

### Sanificazione
Validiazione degli input in base al contesto + eventuale filtering

### Prepared statements
I prepared statements sono dei comandi di molti linguaggi di programmazione che permettono di costruire una query precompilata con alcuni parametri variabili che vengono trattati come stringa nella loro interezza, impedendo che parte di questi possano essere interpretati come caratteri di controllo. 
```
$stmt = $db->prepare(SELECT * FROM users WHERE username = ? AND password = ?” )
$stmt -> execute(array($username,$psw));
```
> [Nel progetto di TIW, li usavamo nelle varie servlet, ad esempio questa di Login](https://github.com/t-arioli/Progetto-TIW-2022/blob/main/TIW-2022-pureHtml/src/main/java/it/project/controllers/Login.java)
>

### Information leakage
Non usare nomi di tabelle come nome di campi.

### Permessi
Limitare i permessi gestendo in maniera conservativa le utenze del DB.

---
Fonti:
- Slides e lezioni dal corso
- [Il mio progetto per il corso "Tecnologie Informatiche per il Web" del 2022](https://github.com/t-arioli/Progetto-TIW-2022)
