You can test each payment method for free. This page provides you with the necessary test credentials.

## Authentication Test Credentials

The Crédit Agricole WooCommerce Extension is preconfigured with test data for

* Crédit Agricole Server Address (URL)
    * For testing: `https://api-test.secure.epaiement-up2pay.fr/`
    * _For going live, use a production endpoint, e.g. `https://api.secure.epaiement-up2pay.fr/`_
* For Credit Card: Crédit Agricole Payment Page v2 Address (URL WPP v2)
    * For testing: `https://page-test.secure.epaiement-up2pay.fr/`
    * _For going live, use a production endpoint, e.g. `https://page.secure.epaiement-up2pay.fr/`_
* Username
* Password
* Merchant Account ID (MAID)
* Secret Key

After the installation process has been completed, these test credentials are automatically available in the corresponding fields on the [payment-method-specific configuration page](Configuration).

## Further Test Credentials

These are the test credentials for the respective payment method environment:

### Testing Credit Card Payments (3D Secure)

| Brand | Card Number | Expiry Date | CVC | ACS Password |
| --- | --- | --- | --- | --- |
| Visa | 4012000300001003 | 01/2023 | 003 | wirecard |

> For additional information and test credentials, see
- [Credit Card Test Credentials](https://doc.wirecard.com/CC_Main.html#CreditCard_TestCredentials)
- [Non-3D Secure Test Credit Cards](https://doc.wirecard.com/CC_Main.html#API_CC_TestCards_Non3D_Process)
- [3D Secure Test Credit Cards](https://doc.wirecard.com/CC_Main.html#API_CC_TestCards_3D)
- [3D Secure 2 Test Credit Cards](https://doc.wirecard.com/CC_Main.html#CreditCard_3DS2_TestCards)

### Testing Alipay Cross-border Payments

| Account Name | Password | Payment Password |
| --- | --- | --- |
| alipaytest20091<span></span>@gmail.com | 111111 | 111111 |

> For additional information and test credentials, see [Alipay Cross-border Test Credentials](https://doc.wirecard.com/AlipayCrossBorder_Main.html#AlipayCrossBorder_TestCredentials).

### Testing Guaranteed Invoice by Crédit Agricole Payments

Enter a date of birth (Minimum age: 18).

> For additional information and test credentials, see [Guaranteed Invoice by Crédit Agricole Test Credentials](https://doc.wirecard.com/GuaranteedInvoice_Main.html#GuaranteedInvoice_TestCredentials).

### Testing iDEAL Payments

Choose a bank and confirm the transaction. No further input required.

> For additional information and test credentials, see [iDEAL Test Credentials](https://doc.wirecard.com/iDEAL_Main.html#iDEAL_TestCredentials).

### Testing Payment On Invoice/ Payment In Advance Payments

No further input required.

> For additional information and test credentials, see [POI/PIA Test Credentials](https://doc.wirecard.com/POIPIA_Main.html#POIPIA_TestCredentials).

### Testing PayPal Payments

| Account Name | Username | Password |
| --- | --- | --- |
| WD PayPal TEST | paypal.buyer2<span></span>@wirecard.com | Wirecardbuyer |

> For additional information and test credentials, see [PayPal Test Credentials](https://doc.wirecard.com/PayPal_Main.html#PayPal_TestCredentials).

### Testing SEPA Direct Debit Payments

| Name | IBAN |
| --- | --- |
| Jane Doe | DE42512308000000060004 |

> For additional information and test credentials, see [SEPA Direct Debit Test Credentials](https://doc.wirecard.com/SEPADirectDebit_Rest.html#SEPADirectDebit_TestCredentials).

### Testing Sofort. Payments

| Country | Bank Name | User ID | Password | Account Number | TAN |
| --- | --- | --- | -- | -- | -- |
| Select any available option | Demo Bank | Any text (min. 4 characters) | Any text (min. 4 characters) | Select any available option | Any text (min. 4 characters) |

> For additional information and test credentials, see [Sofort. Test Credentials](https://doc.wirecard.com/Sofort_Main.html#Sofort_TestCredentials).
