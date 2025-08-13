# SQL Injection
| Parte della sezione su vulnerabilità del Web |
|------------------------------|
| Questa pagina è un approfondimento della sezione [vulnerabilità del Web](./README.md). |

**SQL Injection** è una vulnerabilità che permette di modificare il comportamento di una query SQL laddove i parametri inviati al server vengano inseriti _direttamente_ nella query, lasciando aperta la possibilità dunque di inserire anche **caratteri di controllo** in essa.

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





---
Fonti:
- Slides e lezioni dal corso
