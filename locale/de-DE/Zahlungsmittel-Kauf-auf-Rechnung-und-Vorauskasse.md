## Kauf auf Rechnung
Bei Kauf auf Rechnung erfolgt die Zahlung nach Erhalt der Ware oder Dienstleistung. Eine Rechnung wird entweder mit den bestellten Artikeln geliefert oder unmittelbar nach der Bestellung per E-Mail an den Konsumenten gesendet oder beides. Die Zahlungsbedingungen (z. B. IBAN/BIC des Händlers, Fälligkeitsdatum) sind in der Regel auf der Rechnung angegeben.

## Vorauskasse
Bei der Vorauskasse tätigt der Konsument eine Bestellung und bezahlt nach Erhalt der Zahlungsdetails (IBAN/BIC, Fälligkeitsdatum) des Händlers. Wenn die Transaktion abgeschlossen ist, liefert der Händler die Waren oder Dienstleistungen. Der Kauf wird mit der Lieferung beglichen.

***
Die Entscheidung, ob ein Händler auf die Zahlung wartet oder sofort Waren/Dienstleistungen liefert, unterliegt der Logik des Zahlungsmittels des Händlers. Sie ist für das Crédit Agricole-System nicht relevant; die Logik der Zahlungsabwicklung ist für beide Fälle identisch.
***

# Konfiguration von Kauf auf Rechnung/Vorauskasse
1. Wählen Sie **WooCommerce/Einstellungen.**
2. Klicken Sie auf die Registerkarte **Zahlungen.**
3. Scrollen Sie nach unten bis **Crédit Agricole Kauf auf Rechnung/Vorauskasse.**
[![Konfiguration von Kauf auf Rechnung/Vorauskasse](img/thumbs/Credit_Agricole_Payment_OI_IA_option_700px.png)](img/Credit_Agricole_Payment_OI_IA_option.png)
4. Klicken Sie entweder auf die Schaltfläche **Crédit Agricole Kauf auf Rechnung/Vorauskasse** oder auf die Schaltfläche **Einrichten** (rechts), um die Konfigurationsseite zu öffnen:</br>
[![Konfiguration von Kauf auf Rechnung/Vorauskasse](img/thumbs/Credit_Agricole_Payment_OI_IA_Configuration_700px.png)](img/Credit_Agricole_Payment_OI_IA_Configuration.png)</br>

Stellen Sie das **Zahlungsmittel** auf entweder
 * Kauf auf Rechnung, oder
 * Vorauskasse.

## Zahlungsaktion
Transaktionen mit Kauf auf Rechnung/Vorauskasse erlauben nur die Zahlungsaktion **Genehmigung,** welche den Transaktionstyp **authorization** für das Zahlungsmittel Kauf auf Rechnung/Vorauskasse auslöst.  

Erfolgreiche Transaktionen (d. h. Zahlungen für Bestellungen) sind noch nicht bestätigt, aber der Konsument erhält eine Rechnung mit einer Provider Transaction Reference ID und einer Händlerbankverbindung. Sobald der Konsument den ausstehenden Betrag erfolgreich überwiesen hat, wird die Transaktion gebucht.

## Deskriptor
Der Deskriptor ist der Text, der die Bestellung eines Konsumenten beschreibt. Dieser Text ist auf dem von der Bank ausgestellten Kontoauszug ersichtlich. Der Deskriptor liefert dem Konsumenten Informationen, indem er eine bestimmte Belastung des Konsumentenkontos mit dem dazugehörigen Kauf in Ihrem Onlineshop in Verbindung bringt.  

* Wenn der Deskriptor **Deaktiviert** ist, generiert die Bank des Konsumenten für jeden Kauf einen Standardeintrag.

* Wenn der Deskriptor **Aktiviert** ist, besteht der Standard-Deskriptortext aus den ersten 9 Zeichen des Shop-Namens und der Bestellnummer.</br>
  * Zum Ändern des Deskriptors verwenden Sie die Methode ``create_descriptor`` in der Datei ``woocommerce-credit-agricole-ee/credit-agricole-woocommerce-extension/classes/helper/class-additional-information.php``.</br>
  * Max. Länge: 100 Zeichen.

Aktivieren Sie diese Funktion, um den Deskriptor bei jedem Request/Response zu senden.

## Zusätzliche Informationen mitsenden
Wenn diese Funktion **Aktiviert** ist, werden zusätzliche Daten zum Schutz vor Betrug mitgesendet. Zu diesen zusätzlichen Daten gehören Rechnungs-/Lieferadresse, Warenkorb und Deskriptor.

*Hinweis: Die Zusatzinformationen beinhalten den Deskriptor, auch wenn die Option Deskriptor auf* **Deaktiviert** *gesetzt ist.*

# Unterstützte Folgeoperationen

Um auf Folgeoperationen zuzugreifen, öffnen Sie unter **Crédit Agricole Payment Gateway** die Transaktionstabelle, die alle erfolgreichen Transaktionen auflistet:
[![Crédit Agricole Payment Gateway](img/thumbs/Credit_Agricole_Payment_Gateway_page_1_700px.png)](img/Credit_Agricole_Payment_Gateway_page_1.png)

Klicken Sie auf eine **Transaction ID,** um die Transaktionsdetailansicht zu öffnen. Sie zeigt alle verfügbaren Folgeoperationen an, z. B.:
![Transaktion Crédit Agricole Payment Gateway](img/Credit_Agricole_PPO_Payment_OI_IA.png)

Kauf auf Rechnung/Vorauskasse unterstützt die Folgeoperation **Stornierung.**  

**Stornierung:** Löst den Transaktionstyp **void-authorization** aus. Die Zahlung wird storniert, und die entsprechende Bestellung in der WooCommerce-Auftragsverwaltung wird auf den Status **Storniert** aktualisiert.

***

Bitte beachten Sie, dass die Bestandsverwaltung nicht in den Folgeoperationen enthalten ist, die in der Crédit Agricole Extension ausgelöst werden, sondern nur in der Auftragsverwaltung von WooCommerce.
