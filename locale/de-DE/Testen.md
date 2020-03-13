Sie können jedes Zahlungsmittel kostenlos testen. Auf dieser Seite finden Sie die erforderlichen Test-Zugangsdaten.

## Test-Zugangsdaten zur Authentifizierung
Die Crédit Agricole WooCommerce Extension ist mit Testdaten für folgende Felder vorkonfiguriert:

* Crédit Agricole Server Adresse (URL)
  * Testumgebung: `https://api-test.secure.epaiement-up2pay.fr/`
  * _Für den Produktivbetrieb verwenden Sie bitte einen Endpoint wie z. B. </br> `https://api.secure.epaiement-up2pay.fr/`_
* Für Kreditkarte: Crédit Agricole Payment Page v2 Adresse (URL WPP v2)
  * Testumgebung: `https://page-test.secure.epaiement-up2pay.fr/`
  * _Für den Produktivbetrieb verwenden Sie bitte einen Endpoint wie z. B. </br> `https://page.secure.epaiement-up2pay.fr/`_
* Benutzername (Username)
* Passwort (Password)
* Merchant Account ID (MAID)
* Geheimschlüssel (Secret Key)

Nach Abschluss des Installationsvorgangs sind diese Test-Zugangsdaten automatisch in den entsprechenden Feldern auf der [zahlungsmittelspezifischen Konfigurationsseite](Konfiguration) verfügbar.

## Weitere Test-Zugangsdaten

Die folgenden Test-Zugangsdaten gelten für die entsprechende Zahlungsmittelumgebung:

### Testen von Zahlungen mit Kreditkarte (3D Secure)

| Marke | Kartennummer | Ablaufdatum | CVC | ACS-Passwort |
| --- | --- | --- | --- | --- |
| Visa | 4012000300001003 | 01/2023 | 003 | wirecard |

> Für zusätzliche Informationen und Test-Zugangsdaten, siehe
- [Test-Zugangsdaten für Zahlungen mit Kreditkarte](https://doc.wirecard.com/CC_Main.html#CreditCard_TestCredentials)
- [Test-Kreditkarten ohne 3D Secure](https://doc.wirecard.com/CC_Main.html#API_CC_TestCards_Non3D_Process)
- [Test-Kreditkarten mit 3D Secure](https://doc.wirecard.com/CC_Main.html#API_CC_TestCards_3D)
- [Test-Kreditkarten mit 3D Secure 2](https://doc.wirecard.com/CC_Main.html#CreditCard_3DS2_TestCards)

### Testen von Zahlungen mit Alipay Cross-border

| Kontoname | Passwort | Zahlungspasswort |
| --- | --- | --- |
| alipaytest20091<span></span>@gmail.com | 111111 | 111111 |

> Für zusätzliche Informationen und Test-Zugangsdaten, siehe [Alipay Cross-border Test-Zugangsdaten](https://doc.wirecard.com/AlipayCrossBorder_Main.html#AlipayCrossBorder_TestCredentials).

### Testen von Zahlungen mit Garantierter Kauf auf Rechnung mit Crédit Agricole

Geben Sie ein Geburtsdatum ein (Mindestalter: 18).

> Für zusätzliche Informationen und Test-Zugangsdaten, siehe [Garantierter Kauf auf Rechnung mit Crédit Agricole Test-Zugangsdaten](https://doc.wirecard.com/GuaranteedInvoice_Main.html#GuaranteedInvoice_TestCredentials).

### Testen von Zahlungen mit iDEAL

Wählen Sie eine Bank aus und bestätigen Sie die Transaktion. Es sind keine weiteren Eingaben erforderlich.

> Für zusätzliche Informationen und Test-Zugangsdaten, siehe [iDEAL Test-Zugangsdaten](https://doc.wirecard.com/iDEAL_Main.html#iDEAL_TestCredentials).

### Testen von Zahlungen mit Kauf auf Rechnung/Vorauskasse

Es sind keine weiteren Eingaben erforderlich.

> Für zusätzliche Informationen und Test-Zugangsdaten, siehe [Kauf auf Rechnung/Vorauskasse Test-Zugangsdaten](https://doc.wirecard.com/POIPIA_Main.html#POIPIA_TestCredentials).

### Testen von Zahlungen mit PayPal

| Kontoname | Benutzername | Passwort |
| --- | --- | --- |
| WD PayPal TEST | paypal.buyer2<span></span>@wirecard.com | Wirecardbuyer |

> Für zusätzliche Informationen und Test-Zugangsdaten, siehe [PayPal Test-Zugangsdaten](https://doc.wirecard.com/PayPal_Main.html#PayPal_TestCredentials).

### Testen von Zahlungen mit SEPA-Lastschrift

| Name | IBAN |
| --- | --- |
| Jane Doe | DE42512308000000060004 |

> Für zusätzliche Informationen und Test-Zugangsdaten, siehe [SEPA-Lastschrift Test-Zugangsdaten](https://doc.wirecard.com/SEPADirectDebit_Rest.html#SEPADirectDebit_TestCredentials).

### Testen von Zahlungen mit Sofort.

| Land | Bankname | User ID | Passwort | Kontonummer | TAN |
| --- | --- | --- | -- | -- | -- |
| Wählen Sie eine beliebige Option | Demo Bank | Beliebiger Text (min. 4 Zeichen) | Beliebiger Text (min. 4 Zeichen) | Wählen Sie eine beliebige Option | Beliebiger Text (min. 4 Zeichen) |

> Für zusätzliche Informationen und Test-Zugangsdaten, siehe [Sofort. Test-Zugangsdaten](https://doc.wirecard.com/Sofort_Main.html#Sofort_TestCredentials).
