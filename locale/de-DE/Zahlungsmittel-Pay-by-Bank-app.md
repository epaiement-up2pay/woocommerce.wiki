Mit der Pay by Bank app von Mastercard wird die mobile Geldüberweisung noch einfacher und bequemer. Konsumenten können Zahlungen ohne Eingabe von Zahlungsdaten und Passwort über die App ihrer Bank durchführen.

Die Pay by Bank app ist derzeit *nur in Großbritannien* verfügbar und kann über die Pingit-App von Barclays verwendet werden; weitere Banken werden folgen.

# Konfiguration von Pay by Bank app
1. Wählen Sie **WooCommerce/Einstellungen.**
2. Klicken Sie auf die Registerkarte **Zahlungen.**
3. Scrollen Sie nach unten bis **Crédit Agricole Pay by Bank app.**
4. Klicken Sie entweder auf die Schaltfläche **Crédit Agricole Pay by Bank app** oder auf die Schaltfläche **Einrichten** (rechts), um die Konfigurationsseite zu Pay by Bank app zu öffnen.

## Zahlungsaktion
Transaktionen mit Pay by Bank app erlauben nur die Zahlungsaktion **Direktbuchung,** welche den Transaktionstyp **debit** für Pay by bank app auslöst.  

Erfolgreiche Transaktionen (d. h. Zahlungen für Bestellungen) werden automatisch gebucht und müssen nicht manuell bestätigt werden.

## Deskriptor
Der Deskriptor ist der Text, der die Bestellung eines Konsumenten beschreibt. Dieser Text ist auf dem von der Bank ausgestellten Kontoauszug ersichtlich. Der Deskriptor liefert dem Konsumenten Informationen, indem er eine bestimmte Belastung des Konsumentenkontos mit dem dazugehörigen Kauf in Ihrem Onlineshop in Verbindung bringt.

* Wenn der Deskriptor **Deaktiviert** ist, generiert der Issuer/Acquirer für jeden Kauf einen Standardeintrag.

* Wenn der Deskriptor **Aktiviert** ist, besteht der Standard-Deskriptortext aus den ersten 9 Zeichen des Shop-Namens und der Bestellnummer. Zum Ändern des Deskriptors verwenden Sie die Methode ``create_descriptor`` in der Datei ``woocommerce-credit-agricole-ee/credit-agricole-woocommerce-extension/classes/helper/class-additional-information.php``. Max. Länge: 64 Zeichen.

Aktivieren Sie diese Funktion, um den Deskriptor bei jedem Request/Response zu senden.

## Merchant Return String
Geben Sie ins Feld **Merchant Return String** eine URL ein, um Konsumenten von deren Mobile-Banking-App in Ihren Shop weiterzuleiten.

## Zusätzliche Informationen mitsenden
Wenn diese Funktion **Aktiviert** ist, werden zusätzliche Daten zum Schutz vor Betrug mitgesendet. Zu diesen zusätzlichen Daten gehören Rechnungs-/Lieferadresse, Warenkorb und Deskriptor.

# Unterstützte Folgeoperationen
Um auf Folgeoperationen zuzugreifen, öffnen Sie unter **Crédit Agricole Payment Gateway** die Transaktionstabelle, die alle erfolgreichen Transaktionen auflistet.

Klicken Sie auf eine **Transaction ID**, um die Transaktionsdetailansicht zu öffnen. Sie zeigt alle verfügbaren Folgeoperationen an. 

Pay by Bank app unterstützt die Folgeoperation **Rückerstattung.**

**Rückerstattung** löst den Transaktionstyp **refund-debit** aus. Die Zahlung/Rechnung wird rückerstattet, und die entsprechende Bestellung wird in der Auftragsverwaltung von WooCommerce auf den Status **Rückerstattet** aktualisiert.

**Teilrückerstattung** löst den Transaktionstyp **refund-debit** aus. Diese Folgeoperation kann in der WooCommerce-Auftragsverwaltung ausgelöst werden, wie in [Rückerstattungen in WooCommerce](Rückerstattung-in-WooCommerce) beschrieben.

***

Bitte beachten Sie, dass die Bestandsverwaltung nicht in den Folgeoperationen enthalten ist, die in der Crédit Agricole Extension ausgelöst werden, sondern nur in der Auftragsverwaltung von WooCommerce.
