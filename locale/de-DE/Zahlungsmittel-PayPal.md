PayPal ist ein globales E-Commerce-Unternehmen, das Internet-Zahlungen und Geldtransfers verarbeitet. Es handelt sich um eine Wallet-Zahlungsmethode, die es Konsumenten ermöglicht, Zahlungen zu tätigen und zu erhalten, ohne ihre Finanzinformationen mitteilen zu müssen.

# Konfiguration von PayPal
1. Wählen Sie **WooCommerce/Einstellungen.**
2. Klicken Sie auf die Registerkarte **Zahlungen.**
3. Scrollen Sie nach unten bis **Crédit Agricole PayPal.**</br>
[![Liste der Zahlungen](img/thumbs/Credit_Agricole_PayPal_option_700px.png)](img/Credit_Agricole_PayPal_option.png)
4. Klicken Sie entweder auf die Schaltfläche **Crédit Agricole PayPal** oder auf die Schaltfläche **Einrichten** (rechts), um die PayPal-Konfigurationsseite zu öffnen:  
[![PayPal-Konfiguration](img/thumbs/Credit_Agricole_PayPal_700px.png)](img/Credit_Agricole_PayPal.png)

## Zahlungsaktion
PayPal-Zahlungen können mit zwei verschiedenen Zahlungsaktionen durchgeführt werden:  

**1. Genehmigung:** Zahlungen für Bestellungen werden nicht gebucht, sondern nur vom Konsumenten genehmigt und somit nur reserviert. Für die Buchung muss der Betrag manuell gebucht werden.
  * Diese Zahlungsaktion löst den Transaktionstyp **authorization** für das Zahlungsmittel PayPal aus.
  * Die in der WooCommerce-Auftragsverwaltung erstellte Bestellung wird als **Genehmigt** gekennzeichnet.

**2. Direktbuchung:** Zahlungen für Bestellungen werden automatisch gebucht.
  * Diese Zahlungsaktion löst den Transaktionstyp **purchase** für das Zahlungsmittel PayPal aus.
  * Die in der WooCommerce-Auftragsverwaltung erstellte Bestellung wird als **In Bearbeitung** gekennzeichnet.

## Warenkorb
Als Service für die Konsumenten unterstützt PayPal die Anzeige des Warenkorbinhalts während des Checkouts. Um diese Funktion zu aktivieren, klicken Sie auf das Kontrollkästchen **Warenkorb**.

## Deskriptor
Der Deskriptor ist der Text, der die Bestellung eines Konsumenten beschreibt. Dieser Text ist auf dem von PayPal ausgestellten Kontoauszug ersichtlich. Der Deskriptor liefert dem Konsumenten Informationen, indem er eine bestimmte Belastung des Konsumentenkontos mit dem dazugehörigen Kauf in Ihrem Onlineshop in Verbindung bringt.  

* Wenn der Deskriptor **Deaktiviert** ist, generiert PayPal für jeden Kauf einen Standardeintrag.

* Wenn der Deskriptor **Aktiviert** ist, besteht der Standard-Deskriptortext aus den ersten 9 Zeichen des Shop-Namens und der Bestellnummer.  
Zum Ändern des Deskriptors verwenden Sie die Methode ``create_descriptor`` in der Datei ``woocommerce-credit-agricole-ee/credit-agricole-woocommerce-extension/classes/helper/class-additional-information.php``.   
    * Erlaubte Zeichen: ``Umlaut``, ``0-9``,``a-z``,``A-Z``, `` ``, ``+``, ``,``, ``-``, ``.``
    * Max. Länge: 27 Zeichen.

Klicken Sie auf das Kontrollkästchen, um den Deskriptor bei jedem Request/Response zu senden.

## Zusätzliche Informationen mitsenden
Wenn diese Funktion **Aktiviert** ist, werden zusätzliche Daten zum Schutz vor Betrug mitgesendet. Zu diesen zusätzlichen Daten gehören Rechnungs-/Lieferadresse, Warenkorb und Deskriptor.

*Hinweis: Die Zusatzinformationen beinhalten den Deskriptor, auch wenn die Option Deskriptor auf* **Deaktiviert** *gesetzt ist.*

# Unterstützte Folgeoperationen

Um auf Folgeoperationen zuzugreifen, öffnen Sie unter **Crédit Agricole Payment Gateway** die Transaktionstabelle, die alle erfolgreichen Transaktionen auflistet:
[![Crédit Agricole Payment Gateway](img/thumbs/Credit_Agricole_Payment_Gateway_page_1_700px.png)](img/Credit_Agricole_Payment_Gateway_page_1.png)

Klicken Sie auf eine **Transaction ID,** um die Transaktionsdetailansicht zu öffnen. Sie zeigt alle verfügbaren Folgeoperationen an, z. B.:
![Transaktion Crédit Agricole Payment Gateways](img/Credit_Agricole_PayPal_transdet.png)

Abhängig von den Einstellungen für Ihre **Zahlungsaktion** stehen verschiedene Folgeoperationen zur Verfügung:

## Zahlungsaktion Genehmigung
 **1. Stornierung:** Löst den Transaktionstyp **void-authorization** aus. Die Zahlung wird storniert, und die entsprechende Bestellung in der WooCommerce-Auftragsverwaltung wird auf den Status **Storniert** aktualisiert.

 **2. Buchung:** Löst den Transaktionstyp **capture-authorization** aus. Die Zahlung wird gebucht, und die entsprechende Bestellung in der WooCommerce-Auftragsverwaltung wird auf den Status **In Bearbeitung** aktualisiert.

 **3. Rückerstattung:** Löst den Transaktionstyp **refund-capture** aus. Die Zahlung/Rechnung wird rückerstattet, und die entsprechende Bestellung wird in der Auftragsverwaltung von WooCommerce auf den Status **Rückerstattet** aktualisiert.

 **4. Teilrückerstattung:** Löst den Transaktionstyp **refund-capture** aus. Diese Folgeoperation kann in der WooCommerce-Auftragsverwaltung ausgelöst werden, wie in [Rückerstattungen in WooCommerce](Rückerstattung-in-WooCommerce) beschrieben.

## Zahlungsaktion Direktbuchung
 **1. Rückerstattung:** Löst den Transaktionstyp **refund-debit** aus. Die Zahlung/Rechnung wird rückerstattet, und die entsprechende Bestellung wird in der Auftragsverwaltung von WooCommerce auf den Status **Rückerstattet** aktualisiert.

 **2. Teilrückerstattung:** Löst den Transaktionstyp **refund-debit** aus. Diese Folgeoperation kann in der WooCommerce-Auftragsverwaltung ausgelöst werden, wie in [Rückerstattungen in WooCommerce](Rückerstattung-in-WooCommerce) beschrieben.

***

Bitte beachten Sie, dass die Bestandsverwaltung nicht in den Folgeoperationen enthalten ist, die in der Crédit Agricole Extension ausgelöst werden, sondern nur in der Auftragsverwaltung von WooCommerce.
