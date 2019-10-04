## Configuring a Payment Method
To access the payment-method-specific configuration page, select  
**WooCommerce/Settings/Payments** and select the specific Crédit Agricole payment method you want to configure (e.g. Crédit Agricole iDEAL):
![Configuring a Payment Method](img/Credit_Agricole_Configuration_V2.png)

### Minimum Configuration Options
* **Enable/Disable:**  
Use this checkbox to activate this payment method for your consumers.
If you disable it later on, you can still do post-processing operations for all transactions performed while enabled.
* **Title:**  
Name of the payment method as displayed during checkout.
* **Merchant Account ID (MAID):**  
Enter the **MAID** as provided in your Crédit Agricole contract. You receive a unique **MAID** for each payment method.
* **Secret Key:**  
Enter the **Secret Key** as provided in your Crédit Agricole contract. You receive a unique **Secret Key** for each payment method.
* **Credentials (Username, Password)** for Crédit Agricole server connection (Crédit Agricole Payment Gateway):  
  * For [going live](Going-Live), you will receive credentials after having concluded a Crédit Agricole contract.  
  * Click [here](Testing) for test credentials.

### Authorization and Purchase
Two payment actions are generally available:

* **Authorization:** The amount will be authorized only. You need to  capture it manually later.
* **Purchase:** The amount will be deposited immediately and automatically.

Depending on the payment method, you can execute either:

* **Authorization** and **Purchase** or
* **Authorization** only or
* **Purchase** only.

For further payment-method-specific configuration, go to the respective payment method configuration page.
