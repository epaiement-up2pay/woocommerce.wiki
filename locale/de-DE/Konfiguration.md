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

### Zahlungsmittellogos

In der Crédit Agricole WooCommerce Extension sind für alle verfügbaren Zahlungsmittel Default-Logos/-Icons hinterlegt. Sie können diese durch Ihre eigenen Bilder ersetzen:

1. **Voraussetzung:** Die Crédit Agricole WooCommerce Extension muss auf Ihrem Server installiert sein.
2. Gehen Sie auf Ihrem Server in das folgende Verzeichnis: ``credit-agricole-woocommerce-extension / assets / images``
3. Ersetzen Sie die Logos/Icons dort durch Ihre eigenen.
	- Verwenden Sie dabei die Namen der Default-Logos/-Icons.
	- Erforderliches Bildformat: ``.png``
	- Die Default-Logos/-Icons finden Sie im [Crédit Agricole WooCommerce Extension Repository](https://github.com/epaiement-up2pay/woocommerce/tree/master/credit-agricole-woocommerce-extension/assets/images).

> _Wenn Sie die Crédit Agricole WooCommerce Extension updaten, werden Ihre eigenen Bilder mit den aktuellen Default-Logos/-Icons überschrieben._ </br>
> _Nach einem Update müssen Sie diese erneut ändern._
