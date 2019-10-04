Die SEPA-Überweisung ist kein Zahlungsmittel im herkömmlichen Sinn. Es wird verwendet, um die Zahlungsaktion **Rückerstattung** für andere unterstützte Zahlungsmittel auszuführen: [iDEAL](iDEAL), [SEPA-Lastschrift](Zahlungsmittel-SEPA‐Lastschrift) und [Sofort.](Zahlungsmittel-Sofort.)

Die SEPA-Überweisung muss korrekt eingerichtet sein, damit Sie Rückerstattungen für [iDEAL](Zahlungsmittel-iDEAL), [SEPA-Lastschrift](Zahlungsmittel-SEPA‐Lastschrift) und [Sofort](Zahlungsmittel-Sofort.) durchführen können.

# Konfiguration der SEPA-Überweisung

1. Wählen Sie **WooCommerce/Einstellungen.**
2. Klicken Sie auf die Registerkarte **Zahlungen.**
3. Scrollen Sie nach unten bis **Crédit Agricole SEPA-Überweisung.**</br>
[![Liste der Zahlungen](img/thumbs/Credit_Agricole_SEPA_Credit_Transfer_1_700px.png)](img/Credit_Agricole_SEPA_Credit_Transfer_1.png)
4. Klicken Sie entweder auf die Schaltfläche **Crédit Agricole SEPA-Überweisung** oder auf die Schaltfläche **Einrichten** (rechts), um die Konfigurationsseite zur SEPA-Überweisung zu öffnen:</br>
[![Konfiguration SEPA-Überweisung](img/thumbs/Credit_Agricole_SEPA_Credit_Transfer_config_700px.png)](img/Credit_Agricole_SEPA_Credit_Transfer_config_2.png)

Die SEPA-Überweisung dient der Rückerstattung für die Zahlungsmittel [iDEAL](Zahlungsmittel-iDEAL), [SEPA-Lastschrift](Zahlungsmittel-SEPA‐Lastschrift) und [Sofort](Zahlungsmittel-Sofort.), d. h. der Rückerstattung an den Konsumenten, wenn die gelieferten Waren fehlerhaft sind oder nicht den Erwartungen der Konsumenten entsprechen.

Die folgenden Felder sind *Pflichtfelder*:

* **Merchant Account ID (MAID)**
* **Secret Key**
* **Crédit Agricole Server Adresse (URL)**
* **Benutzername**
* **Passwort**

*Hinweis: Darüber hinaus muss die optionale Funktion **cross-MAID** (cross-payment-method referencing) über den [Crédit Agricole Support](Kontaktinformationen) bestellt und aktiviert werden.*

# Unterstützte Folgeoperationen

**Rückerstattung** löst den Transaktionstyp **sepacredit** aus. Die Zahlung/Rechnung wird rückerstattet, und die entsprechende Bestellung wird in der Auftragsverwaltung von WooCommerce auf den Status **Rückerstattet** aktualisiert.

Die Zahlungsaktion **Rückerstattung** kann auch für einen Teilbetrag der abgeschlossenen Zahlung durchgeführt werden, bis der Gesamtbetrag aufgebraucht ist.

***

Bitte beachten Sie, dass die Bestandsverwaltung nicht in den Folgeoperationen enthalten ist, die in der Crédit Agricole Extension ausgelöst werden, sondern nur in der Auftragsverwaltung von WooCommerce.
