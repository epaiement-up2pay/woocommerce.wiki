eps-Überweisung (electronic payment standard) is one of the most popular e-commerce payment methods in Austria. It is based on the established online banking systems of nearly all Austrian banks.

# eps-Überweisung Configuration
1. Select **WooCommerce/Settings.**
2. Click the **Payments** tab.
3. Scroll down to **Crédit Agricole eps-Überweisung:**
[![eps Configuration](img/thumbs/Credit_Agricole_eps_config_700px.png)](img/Credit_Agricole_eps_config.png)
4. Click either **Crédit Agricole eps-Überweisung** or the **Set up** button (on the right) to open the eps-Überweisung page:
[![eps Configuration](img/thumbs/Credit_Agricole_eps_config_2_700px.png)](img/Credit_Agricole_eps_config_2.png)

## Payment Action
eps-Überweisung transactions only permit the payment action **Purchase,** which triggers the transaction type **debit** for payment method eps-Überweisung.

Successful transactions (i.e. payments for orders) are captured/invoiced automatically and do not have to be confirmed manually.  

## Descriptor
The descriptor is the text representing an order on the consumer's bank statement issued by their bank. It provides information for the consumer, as it associates a specific debit on the consumer's account with the respective purchase in your shop.
* If the descriptor is **Disabled,** the consumer's bank generates a default entry for each purchase.
* If the descriptor is **Enabled,** the descriptor text consists of the first 9 characters of the shop name and the order number. To modify the descriptor, use the method ``create_descriptor`` in the file ``woocommerce-credit-agricole-ee/credit-agricole-woocommerce-extension/classes/helper/class-additional-information.php``. Max. length: 64 characters.

Enable this feature to send the descriptor with each request/response.

## Send Additional Information
If this feature is **Enabled,** additional data will be sent for the purposes of fraud protection. This additional data includes billing/shipping address, shopping basket, and descriptor.

*Note: The additional information includes the descriptor even if the descriptor option is set to* **Disabled.**

# Supported Post-Processing Operations

Post-processing operations are currently not available for eps-Überweisung.
