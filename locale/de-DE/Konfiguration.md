## Konfigurieren eines Zahlungsmittels
Um auf die zahlungsmittelspezifische Konfigurationsseite zuzugreifen, wählen Sie  
**WooCommerce/Einstellungen/Zahlungen** und wählen Sie das Crédit Agricole-Zahlungsmittel (z. B. Crédit Agricole iDEAL), das Sie konfigurieren möchten:
![Konfiguration eines Zahlungsmittels](img/Credit_Agricole_Configuration_V2.png)

### Minimale Konfigurationsoptionen
* **Aktivieren/Deaktivieren:**  
Verwenden Sie dieses Kontrollkästchen, um dieses Zahlungsmittel für Ihre Konsumenten zu aktivieren.
Wenn Sie es später deaktivieren, können Sie weiterhin Folgeoperationen für alle Transaktionen durchführen, die während der Aktivierung durchgeführt wurden.
* **Titel:**  
Name des Zahlungsmittels, das während des Checkouts angezeigt wird.
* **Merchant Account ID (MAID):**  
Geben Sie die **MAID** wie in Ihrem Crédit Agricole-Vertrag angegeben ein. Sie erhalten für jedes Zahlungsmittel eine eindeutige **MAID.**
* **Geheimschlüssel (Secret Key):**  
Geben Sie den **Geheimschlüssel** wie in Ihrem Crédit Agricole-Vertrag angegeben ein. Sie erhalten für jedes Zahlungsmittel einen eindeutigen **Geheimschlüssel.**
* **Zugangsdaten (Benutzername, Passwort)** für die Crédit Agricole-Serververbindung (Crédit Agricole Payment Gateway):  
  * Für den [Produktivbetrieb](Produktivbetrieb) erhalten Sie nach Abschluss eines Crédit Agricole-Vertrags die Zugangsdaten.  
  * Klicken Sie [hier](Testen), um die Test-Zugangsdaten zu erhalten.

### Genehmigung und Buchung
Zwei Zahlungsaktionen stehen generell zur Verfügung:

* **Genehmigung:** Der Betrag wird nur genehmigt. Er muss später manuell gebucht werden.
* **Direktbuchung:** Der Betrag wird sofort und automatisch gebucht.

Je nach Zahlungsmittel können Sie entweder:

* **Genehmigung** und **Direktbuchung** oder nur
* **Genehmigung** oder nur
* **Direktbuchung** ausführen.

Für eine weitere zahlungsmittelspezifische Konfiguration wechseln Sie bitte zur Konfigurationsseite des entsprechenden Zahlungsmittels.
