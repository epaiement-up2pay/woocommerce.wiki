Sofort (auch bekannt als Pay Now., Online Bank Transfer., früher bekannt als SOFORT, SOFORTÜBERWEISUNG) ist ein von Klarna bereitgestelltes Online-Direktzahlungsmittel. Sofort nutzt von Banken eingerichtete Online-Banking-Systeme und fungiert als Vermittler zwischen einem Online-Shop und dem Online-Banking-Konto eines Konsumenten.

# Konfiguration von Sofort.
1. Wählen Sie **WooCommerce/Einstellungen.**
2. Klicken Sie auf die Registerkarte **Zahlungen.**
3. Scrollen Sie nach unten bis **Crédit Agricole Sofort.**</br>
[![Liste der Zahlungen](img/thumbs/Credit_Agricole_Sofort_1_700px.png)](img/Credit_Agricole_Sofort_1.png)
4. Klicken Sie entweder auf die Schaltfläche **Crédit Agricole Sofort.** oder auf die Schaltfläche **Einrichten** (rechts), um die Sofort-Konfigurationsseite zu öffnen:</br>
[![Sofort.-Konfiguration](img/thumbs/Credit_Agricole_Sofort_config_2_700px.png)](img/Credit_Agricole_Sofort_config_2.png)

## Zahlungsaktion
Sofort-Transaktionen erlauben nur die Zahlungsaktion **Direktbuchung,** welche den Transaktionstyp **debit** für das Zahlungsmittel Sofort auslöst.

Erfolgreiche Transaktionen (d.h. Zahlungen für Bestellungen) werden automatisch gebucht und müssen nicht manuell bestätigt werden.  

## Zusätzliche Informationen mitsenden
Wenn diese Funktion **Aktiviert** ist, werden zusätzliche Daten zum Schutz vor Betrug mitgesendet. Zu diesen zusätzlichen Daten gehören Rechnungs-/Lieferadresse und Warenkorb.

## Deskriptor
Der Deskriptor ist der Text, der die Bestellung eines Konsumenten beschreibt. Dieser Text ist auf dem von der Bank ausgestellten Kontoauszug ersichtlich. Der Deskriptor liefert dem Konsumenten Informationen, indem er eine bestimmte Belastung des Konsumentenkontos mit dem dazugehörigen Kauf in Ihrem Onlineshop in Verbindung bringt.

* Für Sofort *muss* jeder Request/Response den Deskriptor enthalten. Die Extension stellt sicher, dass der Deskriptor bei jedem Request/Response gesendet wird.
* Standardmäßig besteht der Deskriptor aus den ersten 9 Zeichen des Shop-Namens und der Bestellnummer.
</br>Zum Ändern des Deskriptors verwenden Sie die Methode ``create_descriptor`` in der Datei ``woocommerce-credit-agricole-ee/credit-agricole-woocommerce-extension/classes/helper/class-additional-information.php``.  
    * Erlaubte Zeichen: ``Umlaut``, ``0-9``,``a-z``,``A-Z``, `` ``, ``+``, ``,``, ``-``, ``.``  
    * Max. Länge: 27 Zeichen.

# Unterstützte Folgeoperationen

Um auf Folgeoperationen zuzugreifen, öffnen Sie unter **Crédit Agricole Payment Gateway** die Transaktionstabelle, die alle erfolgreichen Transaktionen auflistet:
[![Crédit Agricole Payment Gateway](img/thumbs/Credit_Agricole_Payment_Gateway_page_1_700px.png)](img/Credit_Agricole_Payment_Gateway_page_1.png)

Klicken Sie auf eine **Transaction ID,** um die Transaktionsdetailansicht zu öffnen. Sie zeigt alle verfügbaren Folgeoperationen an, z. B.:
![Transaktion Crédit Agricole Payment Gateway](img/Credit_Agricole_Sofort_trans_det.png)

Sofort unterstützt die Folgeoperation **Rückerstattung** per SEPA-Überweisung. Weitere Informationen zur Aktivierung und Konfiguration von Rückerstattungen für Sofort finden Sie auf der Seite [SEPA-Überweisung](Zahlungsmittel-SEPA‐Überweisung).

**Rückerstattung** löst den Transaktionstyp **sepacredit** aus. Die Zahlung/Rechnung wird rückerstattet, und die entsprechende Bestellung wird in der Auftragsverwaltung von WooCommerce auf den Status **Rückerstattet** aktualisiert.
***

Bitte beachten Sie, dass die Bestandsverwaltung nicht in den Folgeoperationen enthalten ist, die in der Crédit Agricole Extension ausgelöst werden, sondern nur in der Auftragsverwaltung von WooCommerce.
