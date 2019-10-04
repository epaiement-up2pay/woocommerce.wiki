Sofort (also known as Pay Now., Online Bank Transfer., formerly known as SOFORT, SOFORTÜBERWEISUNG) is an online direct payment method provided by Klarna. Sofort uses online banking systems established by banks and acts as an intermediary between an online shop and a consumer's online banking account.

# Sofort. Configuration
1. Select **WooCommerce/Settings.**
2. Click the **Payments** tab.
3. Scroll down to **Crédit Agricole Sofort.**</br>
[![List of payments](img/thumbs/Credit_Agricole_Sofort_1_700px.png)](img/Credit_Agricole_Sofort_1.png)
4. Click either **Crédit Agricole Sofort.** or the **Set up** button (on the right) to open the Sofort configuration page:</br>
[![Sofort. Configuration](img/thumbs/Credit_Agricole_Sofort_config_2_700px.png)](img/Credit_Agricole_Sofort_config_2.png)

## Payment Action
Sofort transactions allow only payment action **Purchase,** which triggers the transaction type **debit** for payment method Sofort.

Successful transactions (i.e. payments for orders) are captured/invoiced automatically and do not have to be confirmed manually.  

## Send Additional Information
If this feature is **Enabled,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address and shopping basket.

## Descriptor
The descriptor is the text representing an order on the consumer's bank statement issued by their bank. It provides information for the consumer, as it associates a specific debit on the consumer's account with the respective purchase in your shop.

* For Sofort, each request/response *must* contain the descriptor. The extension ensures that the descriptor is sent with each request/response.
* By default, the descriptor text consists of the first 9 characters of the shop name and the order number.
</br>To modify the descriptor, use the method ``create_descriptor`` in the file ``woocommerce-credit-agricole-ee/credit-agricole-woocommerce-extension/classes/helper/class-additional-information.php``.  
    * Allowed characters: ``umlaut``, ``0-9``,``a-z``,``A-Z``, `` ``, ``+``, ``,``, ``-``, ``.``  
    * Max. length: 27 characters.

# Supported Post-Processing Operations

To access post-processing operations, go to **Crédit Agricole Payment Gateway**  to open the transaction table, which lists all successful transactions:
[![Crédit Agricole Payment Gateway](img/thumbs/Credit_Agricole_Payment_Gateway_page_1_700px.png)](img/Credit_Agricole_Payment_Gateway_page_1.png)

Click a **Transaction ID** to open the transaction detail view. It shows all available post-processing operations, e.g.:
![Crédit Agricole Payment Gateway Transactiondetails](img/Credit_Agricole_Sofort_trans_det.png)

Sofort supports the post-processing operation **Refund** via SEPA Credit Transfer. For more details on how to enable and configure refunds for Sofort, please see the [SEPA Credit Transfer](SEPA-Credit-Transfer) page.

**Refund** triggers transaction type **sepacredit.** The payment/invoice will be refunded, and the corresponding order in WooCommerce order management will be updated to status **Refunded.**
***

Please be aware that stock management is not included in the post-processing operations triggered in the Crédit Agricole extension but only in WooCommerce order management.
