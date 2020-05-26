## Database

Di seguito viene rappresentato lo schema E/R: 

![](https://github.com/CuruliucSebastian5CiPeano/GPO-Software-Project-SONYSZ-Society-/blob/master/Database%20Schema%20ER.PNG)

Lo schema è tradotto nel seguente modo:
- **Cliente**: IDCliente(**PK**), Nome, Cognome, Indirizzo, Città, Email, Telefono;
- **Dipendente**: IDDipendente(**PK**), Nome, Cognome, Email, password;
- **Prodotto**: IDProdotto(**PK**), Tipo, aziendaProduttrice, Prezzo, Descrizione, sedeAppartenenza, disponibilità;
- **Negozio**: Indirizzo (**PK**), Città, CAP

Tutti gli attributi con i vari valori saranno di tipo **string**.