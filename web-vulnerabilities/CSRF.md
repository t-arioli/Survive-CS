# Cross Site Request Forgery
| Parte della sezione su vulnerabilità del Web |
|------------------------------|
| Questa pagina è un approfondimento della sezione [vulnerabilità del Web](./README.md). |

**Cross Site Request Forgery** (**CSRF**) è una vulnerabilità che sfrutta il funzionamento dei Cookie. Infatti, quando un browser ha una sessione ancora attiva di Cookies verso un sito (o dominio), automaticamente allega il Cookie ad ogni richiesta verso questo sito. Ma lato server è impossibile capire se dal browser le richieste che stanno arrivando siano malevoli o no, in quanto _è il browser stesso_ ad essere autorizzato. 

Qui entra in scena l'attaccante: tramite l'esecuzione di una richiesta (in una pagina scaricata) nel browser autenticato, questa verrà inviata allegando il Cookie di sessione contenuto nel browser, validando così l'operazione.

Condiseriamo ad esempio 3 attori: la vittima, mybank.com e attacker.com
1. La vittima si autentica su mybank.com con le sue credenziali. Ora nel suo browser c'è un Cookie con la sessione attiva.
2. La vittima visita attacker.com. Per funzionare la vittima deve continuare ad avere il Cookie con la sessione attiva.
3. La pagina di attacker.com contiene il seguente script:
   ```
   <form action="https://mybank.com/transfer.jsp" method="POST">
       <input name="recipient" value="attacker" />
       <input name="amount" value="50000" />
   </form>
   <script>document.forms[0].submit()</script>
   ```
4. Nel momento in cui la pagina viene "eseguita" dal browser della vittima, viene inviata una HTTP request a mybank.com:
   ```
   POST transfer.jsp HTTP/1.1
   Cookie: <mybank.com auth cookie>
   recipient=attacker&amaount=1000
   ```
### Mitigazioni
- **CSRF Session tokens**: il server genera un numero causale ad ogni GET per una pagina contenente una Form sensibile. Questo numero è generato in maniera pseudocausale usando (anche) il sessionId del Cookie contenuto nella GET: in questo modo abbiamo un numero univoco, chiamato **token** o anche **challenge**. Questo viene inserito come campo hidden nella Form e dovrà essere incluso nel momento in cui il client la completa e invia la POST. Qui per esempio il token è 9GiKZU6HoR:
  ```
  <form class="form-signin" method="post">
      <h3 class="form-signin-heading">Transfer money</h3>
      [...]
      <input type="number" id="inputAmount" name="amt" class="form-control" placeholder="Amount" required>
      <input type="hidden" value="9GiKZU6HoR" name="csrf_token">
      <button class="btn btn-lg btn-primary btn-block" type="submit">Confirm</button>
  </form>
  ```
  Solo le richieste contenenti il token corretto sono autorizzate. In questo modo la Form del CSRF non verrebbe autorizzata, purché questo token non venga conservato nel Cookie.
- **SameSite Cookies**: non permettere al browser di inviare alcun Cookie quando la request è generata da diversi websites. Questo è possibile settando gli attributi del Cookie:
  - `SameSite=strict`: non permettere alcun sito
  - `SameSite=lax`: permette solo il cross siting per siti dello stesso dominio.

---
Fonti:
- Slides e lezioni dal corso
- Gollmann: "Computer Security", cap. 18.5
