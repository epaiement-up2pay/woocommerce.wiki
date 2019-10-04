iDEAL ist ein beliebtes Zahlungsmittel im E-Commerce in den Niederlanden. Die Konsumenten kaufen online und überweisen das Geld direkt von ihrem Bankkonto. iDEAL arbeitet mit führenden niederländischen Banken zusammen und nutzt die Online-Banking-Systeme der Banken für den Zahlungsverkehr.

# iDEAL-Konfiguration
1. Wählen Sie **WooCommerce/Einstellungen.**
2. Klicken Sie auf die Registerkarte **Zahlungen.**
3. Scrollen Sie nach unten bis **Crédit Agricole iDEAL.**</br>
  [![iDEAL-Konfiguration](img/thumbs/Credit_Agricole_iDEAL_option_700px.png)](img/Credit_Agricole_iDEAL_option.png)
4. Klicken Sie entweder auf die Schaltfläche **Crédit Agricole iDEAL** oder auf die Schaltfläche **Einrichten** (rechts), um die iDEAL-Konfigurationsseite zu öffnen:</br>
  [![iDEAL-Konfiguration](img/thumbs/Credit_Agricole_iDEAL_Configuration_700px.png)](img/Credit_Agricole_iDEAL_Configuration_new.png)

## Zahlungsaktion
iDEAL-Transaktionen erlauben nur die Zahlungsaktion **Direktbuchung,** welche den Transaktionstyp **debit** für iDEAL auslöst.

Erfolgreiche Transaktionen (d. h. Zahlungen für Bestellungen) werden automatisch gebucht und müssen nicht manuell bestätigt werden.  

## Deskriptor
Der Deskriptor ist der Text, der die Bestellung eines Konsumenten beschreibt. Dieser Text ist auf dem von der Bank ausgestellten Kontoauszug ersichtlich. Der Deskriptor liefert dem Konsumenten Informationen, indem er eine bestimmte Belastung des Konsumentenkontos mit dem dazugehörigen Kauf in Ihrem Onlineshop in Verbindung bringt.  

* Wenn der Deskriptor **Deaktiviert** ist, generiert die Bank des Konsumenten für jeden Kauf einen Standardeintrag.

* Wenn der Deskriptor **Aktiviert** ist, besteht der Deskriptortext aus den ersten 9 Zeichen des Shop-Namens und der Bestellnummer.  
    * Erlaubte Zeichen: ``Umlaut``, ``0-9``,``a-z``,``A-Z``, `` ``, ``+``, ``,``, ``-``, ``.``
    * Max. Länge: 35 Zeichen

Aktivieren Sie diese Funktion, um den Deskriptor bei jedem Request/Response zu senden.

## Zusätzliche Informationen mitsenden
Wenn diese Funktion **Aktiviert** ist, werden zusätzliche Daten zum Schutz vor Betrug mitgesendet. Zu diesen zusätzlichen Daten gehören Rechnungs-/Lieferadresse, Warenkorb und Deskriptor.

*Hinweis: Die Zusatzinformationen beinhalten den Deskriptor, auch wenn die Option Deskriptor auf* **Deaktiviert** *gesetzt ist.*

# Unterstützte Folgeoperationen

Um auf Folgeoperationen zuzugreifen, öffnen Sie unter **Crédit Agricole Payment Gateway** die Transaktionstabelle, die alle erfolgreichen Transaktionen auflistet:
[![Crédit Agricole Payment Gateway](img/thumbs/Credit_Agricole_Payment_Gateway_page_1_700px.png)](img/Credit_Agricole_Payment_Gateway_page_1.png)

Klicken Sie auf eine **Transaction ID,** um die Transaktionsdetailansicht zu öffnen. Sie zeigt alle verfügbaren Folgeoperationen an, z. B.:
![Transaktion Crédit Agricole Payment Gateway](img/Credit_Agricole_PPO_iDEAL.png)

iDEAL unterstützt die Folgeoperation **Rückerstattung** per SEPA-Überweisung. Weitere Informationen zur Aktivierung und Konfiguration von Rückerstattungen für iDEAL finden Sie auf der Seite [SEPA-Überweisung.](Zahlungsmittel-SEPA‐Überweisung)

**Rückerstattung** löst den Transaktionstyp **sepacredit** aus. Die Zahlung/Rechnung wird rückerstattet, und die entsprechende Bestellung wird in der Auftragsverwaltung von WooCommerce auf den Status **Rückerstattet** aktualisiert.
***

Bitte beachten Sie, dass die Bestandsverwaltung nicht in den Folgeoperationen enthalten ist, die in der Crédit Agricole Extension ausgelöst werden, sondern nur in der Auftragsverwaltung von WooCommerce.
