Alipay Cross-border ist eines der beliebtesten Wallet-Systeme in China. Es erleichtert chinesischen Konsumenten internationales Onlineshopping: Sie können mit Renminbi (RMB) bezahlen. Alipay Cross-border übernimmt den Geldwechsel und überweist den Betrag in der Währung des Händlers.

# Konfiguration von Alipay Cross-border
1. Wählen Sie **WooCommerce/Einstellungen.**
2. Klicken Sie auf die Registerkarte **Zahlungen.**
3. Scrollen Sie nach unten bis **Crédit Agricole Alipay Cross-border.**</br>
  [![Alipay Cross-border Konfiguration](img/thumbs/Credit_Agricole_Alipay_option_small.png)](img/Credit_Agricole_Alipay_option.png)
4. Klicken Sie entweder auf die Schaltfläche **Crédit Agricole Alipay Cross-border** oder auf die Schaltfläche **Einrichten** (rechts), um die Konfigurationsseite zu Alipay Cross-border zu öffnen:</br>
  [![Alipay Cross-border Konfiguration](img/thumbs/Credit_Agricole_Alipay_Cross-border.png)](img/Credit_Agricole_Alipay_Configuration.png)

## Zahlungsaktion
Alipay Cross-border erlaubt nur die Zahlungsaktion **Direktbuchung,** welche den Transaktionstyp **debit** für Alipay Cross-border auslöst.
Erfolgreiche Transaktionen (d. h. Zahlungen für Bestellungen) werden automatisch gebucht und müssen nicht manuell bestätigt werden.

## Deskriptor
Der Deskriptor ist der Text, der die Bestellung eines Konsumenten beschreibt. Dieser Text ist auf dem von der Bank ausgestellten Kontoauszug ersichtlich. Der Deskriptor liefert dem Konsumenten Informationen, indem er eine bestimmte Belastung des Konsumentenkontos mit dem dazugehörigen Kauf in Ihrem Onlineshop in Verbindung bringt.  

* Wenn der Deskriptor **Deaktiviert** ist, generiert der Issuer/Acquirer für jeden Kauf einen Standardeintrag.

* Wenn der Deskriptor **Aktiviert** ist, besteht der Standard-Deskriptortext aus den ersten 9 Zeichen des Shop-Namens und der Bestellnummer. </br> Zum Ändern des Deskriptors verwenden Sie die Methode ``create_descriptor`` in der Datei ``woocommerce-credit-agricole-ee/credit-agricole-woocommerce-extension/classes/helper/class-additional-information.php``. Max. Länge: 64 Zeichen.  

Aktivieren Sie diese Funktion, um den Deskriptor bei jedem Request/Response zu senden.

## Zusätzliche Informationen mitsenden
Wenn diese Funktion **Aktiviert** ist, werden zusätzliche Daten zum Schutz vor Betrug mitgesendet. Zu diesen zusätzlichen Daten gehören Rechnungs-/Lieferadresse, Warenkorb und Deskriptor.

*Hinweis: Die Zusatzinformationen beinhalten den Deskriptor, auch wenn die Option Deskriptor auf* **Deaktiviert** *gesetzt ist.*

# Unterstützte Folgeoperationen

Um auf Folgeoperationen zuzugreifen, öffnen Sie unter **Crédit Agricole Payment Gateway** die Transaktionstabelle, die alle erfolgreichen Transaktionen auflistet:
[![Crédit Agricole Payment Gateway](img/thumbs/Credit_Agricole_Payment_Gateway_page_1_700px.png)](img/Credit_Agricole_Payment_Gateway_page_1.png)

Klicken Sie auf eine **Transaction ID,** um die Transaktionsdetailansicht zu öffnen. Sie zeigt alle verfügbaren Folgeoperationen an, z. B.:
![Transaktion Crédit Agricole Payment Gateway](img/Credit_Agricole_PPO_Alipay.png)

Alipay Cross-border unterstützt die Folgeoperation **Rückerstattung.**  

**Rückerstattung** löst den Transaktionstyp **refund-debit** aus. Die Zahlung/Rechnung wird rückerstattet, und die entsprechende Bestellung wird in der Auftragsverwaltung von WooCommerce auf den Status **Rückerstattet** aktualisiert.

**Teilrückerstattung** löst den Transaktionstyp **refund-debit** aus. Diese Folgeoperation kann in der WooCommerce-Auftragsverwaltung ausgelöst werden, wie in [Rückerstattungen in WooCommerce](Rückerstattung-in-WooCommerce) beschrieben.

***

Bitte beachten Sie, dass die Bestandsverwaltung nicht in den Folgeoperationen enthalten ist, die in der Crédit Agricole Extension ausgelöst werden, sondern nur in der Auftragsverwaltung von WooCommerce.
