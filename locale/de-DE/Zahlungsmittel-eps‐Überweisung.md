eps-Überweisung (elektronischer Zahlungsstandard) ist eines der beliebtesten Zahlungsmittel im E-Commerce in Österreich. Es verwendet das bestehende Online-Banking-System nahezu aller österreichischen Banken.

# Konfiguration von eps-Überweisung
1. Wählen Sie **WooCommerce/Einstellungen.**
2. Klicken Sie auf die Registerkarte **Zahlungen.**
3. Scrollen Sie nach unten bis **Crédit Agricole eps-Überweisung.**</br>
  [![Konfiguration eps-Überweisung](img/thumbs/Credit_Agricole_eps_config_700px.png)](img/Credit_Agricole_eps_config.png)
4. Klicken Sie entweder auf die Schaltfläche **Crédit Agricole eps-Überweisung** oder auf die Schaltfläche **Einrichten** (rechts), um die Konfigurationsseite zu eps-Überweisung zu öffnen:</br>
  [![Konfiguration eps-Überweisung](img/thumbs/Credit_Agricole_eps_config_2_700px.png)](img/Credit_Agricole_eps_config_2.png)

## Zahlungsaktion
Transaktionen mit eps-Überweisung erlauben nur die Zahlungsaktion **Direktbuchung,** welche den Transaktionstyp **debit** für das Zahlungsmittel eps-Überweisung auslöst.

Erfolgreiche Transaktionen (d. h. Zahlungen für Bestellungen) werden automatisch gebucht und müssen nicht manuell bestätigt werden.  

## Deskriptor
Der Deskriptor ist der Text, der die Bestellung eines Konsumenten beschreibt. Dieser Text ist auf dem von der Bank ausgestellten Kontoauszug ersichtlich. Der Deskriptor liefert dem Konsumenten Informationen, indem er eine bestimmte Belastung des Konsumentenkontos mit dem dazugehörigen Kauf in Ihrem Onlineshop in Verbindung bringt.  

* Wenn der Deskriptor **Deaktiviert** ist, generiert die Bank des Konsumenten für jeden Kauf einen Standardeintrag.

* Wenn der Deskriptor **Aktiviert** ist, besteht der Deskriptortext aus den ersten 9 Zeichen des Shop-Namens und der Bestellnummer. Zum Ändern des Deskriptors verwenden Sie die Methode ``create_descriptor`` in der Datei ``woocommerce-credit-agricole-ee/credit-agricole-woocommerce-extension/classes/helper/class-additional-information.php``. Max. Länge: 64 Zeichen.

Aktivieren Sie diese Funktion, um den Deskriptor bei jedem Request/Response zu senden.

## Zusätzliche Informationen mitsenden
Wenn diese Funktion **Aktiviert** ist, werden zusätzliche Daten zum Schutz vor Betrug mitgesendet. Zu diesen zusätzlichen Daten gehören Rechnungs-/Lieferadresse, Warenkorb und Deskriptor.

*Hinweis: Die Zusatzinformationen beinhalten den Deskriptor, auch wenn die Option Deskriptor auf* **Deaktiviert** *gesetzt ist.*

# Unterstützte Folgeoperationen

Für eps-Überweisung sind derzeit keine Folgeoperationen verfügbar.
