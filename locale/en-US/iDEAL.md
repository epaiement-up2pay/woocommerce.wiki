iDEAL is a popular e-commerce payment method in the Netherlands. Consumers can make online purchases using direct transfers from their bank accounts. iDEAL works together with leading Dutch banks, using the banks' online banking systems to carry out payment transactions.

# iDEAL Configuration
1. Select **WooCommerce/Settings.**
2. Click the **Payments** tab.
3. Scroll down to **Crédit Agricole iDEAL.**</br>
  [![iDEAL Configuration](img/thumbs/Credit_Agricole_iDEAL_option_700px.png)](img/Credit_Agricole_iDEAL_option.png)
4. Click either **Crédit Agricole iDEAL** or the **Set up** button (on the right) to open the iDEAL configuration page:</br>
  [![iDEAL Configuration](img/thumbs/Credit_Agricole_iDEAL_Configuration_700px.png)](img/Credit_Agricole_iDEAL_Configuration_new.png)

## Payment Action
iDEAL transactions allow only payment action **Purchase,** which triggers the transaction type **debit** for payment method iDEAL.

Successful transactions (i.e. payments for orders) are captured/invoiced automatically and do not have to be confirmed manually.  

## Descriptor
The descriptor is the text representing an order on the consumer's bank statement issued by their bank. It provides information for the consumer, as it associates a specific debit on the consumer's account with the respective purchase in your shop.  

* If the descriptor is **Disabled,** the consumer's bank generates a default entry for each purchase.

* If the descriptor is **Enabled,** the descriptor text consists of the first 9 characters of the shop name and the order number.  
    * Allowed characters: ``umlaut``, ``0-9``,``a-z``,``A-Z``, `` ``, ``+``, ``,``, ``-``, ``.``
    * Max. length: 35 characters

Enable this feature to send the descriptor with each request/response.

## Send Additional Information
If this feature is **Enabled,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address, shopping basket and descriptor.

*Note: The additional information includes the descriptor even if the descriptor option is set to* **Disabled.**

# Supported Post-Processing Operations

To access post-processing operations, go to **Crédit Agricole Payment Gateway** to open the transaction table, which lists all successful transactions:
[![Crédit Agricole Payment Gateway](img/thumbs/Credit_Agricole_Payment_Gateway_page_1_700px.png)](img/Credit_Agricole_Payment_Gateway_page_1.png)

Click a **Transaction ID** to open the transaction detail view. It shows all available post-processing operations, e.g.:
![Crédit Agricole Payment Gateway Transaction](img/Credit_Agricole_PPO_iDEAL.png)

iDEAL supports the post-processing operation **Refund** via SEPA Credit Transfer. For more details on how to enable and configure refunds for iDEAL, please see the [SEPA Credit Transfer](SEPA-Credit-Transfer) page.

**Refund** triggers transaction type **sepacredit.** The payment/invoice will be refunded, and the corresponding order in WooCommerce order management will be updated to status **Refunded.**
***

Please be aware that stock management is not included in the post-processing operations triggered in the Crédit Agricole extension but only in WooCommerce order management.
