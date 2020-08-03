## Configuring the WooCommerce Checkout Page

By default, the WooCommerce checkout page displays the following input fields / information:

1. Billing details
2. Shipping details (can be displayed if different from billing details) <br/>
   > _To enable shipping for WooCommerce, configure your shipping zones and methods first._ <br/>
   > _Select **WooCommerce/Settings,** and click the **Shipping** tab._
3. Order overview
4. Selected [payment method](Home#supported-payment-methods)
5. Privacy policy notice <br/>

[![Checkout Page](img/thumbs/Credit_Agricole_Checkout_Page_ed_scal.png)](img/Credit_Agricole_Checkout_Page_ed.png)


### Billing Details

**Available fields:**<br/>
- First name (\*)
- Last name (\*)
- Company name (optional)
- Country/Region (\*)
- Street address (address line 1) (\*)
- Street address (address line 2)
- Postcode/ZIP (\*)
- Town/City (\*)
- Phone
- Email address (\*)

> _Fields marked with (\*) are mandatory for a 3D Secure 2 payment process. They are **required** by default. If you run a default installation, no changes are required on your end to be compliant with 3D Secure 2._

You can change the cardinality (i.e. required/optional/hidden) of _Company name (optional), Address line 2_ and _Phone:_

1. Select **Appearance** in your WordPress admin interface.
2. Navigate to **Customize/WooCommerce/Checkout.**
3. Select the desired value from the drop-down list: <br/>
[![Field Customization](img/thumbs/Credit_Agricole_Customize_Cardinality_Fields_ed_scal_2.png)](img/Credit_Agricole_Customize_Cardinality_Fields_ed_2.png)

4. Click **Publish** to save the changes.    


### Shipping Details

By default, the billing address is set up as the shipping address. If billing and shipping addresses differ, consumers can display additional input fields for shipping details by checking the checkbox **Ship to a different address?**

**Available fields:**<br/>
- First name (\*)
- Last name (\*)
- Company name (optional)
- Country/Region (\*)
- Street address (address line 1) (\*)
- Street address (address line 2)
- Postcode/ZIP (\*)
- Town/City (\*)
- Order notes (optional)

> _Fields marked with (\*) are mandatory for a 3D Secure 2 payment process. They are **required** by default. If you run a default installation, no changes are required on your end to be compliant with 3D Secure 2._ <br/>

You cannot change the cardinality of the shipping details fields. These settings correspond with the **Billing Details** field settings.


### Guest Checkout

1. To enable/disable the **Guest Checkout** feature, select **WooCommerce/Settings.**
2. Click the **Accounts & Privacy** tab.
3. Check/Clear the **Allow customers to place orders without an account** checkbox: <br/>
[![Guest Checkout](img/thumbs/Credit_Agricole_Guest_Checkout_ed_scal.png)](img/Credit_Agricole_Guest_Checkout_ed.png)

4. Click **Save Changes** to save the changes.


### Terms and Conditions

1. To add terms and conditions to your shop, select **WooCommerce/Settings.**
2. Click the **Advanced** tab.
3. Select the page to be displayed as your **Terms and Conditions** page from the drop-down list: <br/>
[![Terms and Conditions](img/thumbs/Credit_Agricole_Terms_and_Conditions_ed_scal.png)](img/Credit_Agricole_Terms_and_Conditions_ed.png)

4. Click **Save Changes** to save the changes.


### Additional Fields

By default, WooCommerce does not allow you to add custom fields to the checkout process. This can only be done with custom coding or by using an additional WordPress plugin.

Free plugins:
- [Checkout Manager for WooCommerce](https://wordpress.org/plugins/woocommerce-checkout-manager/)
- [Checkout Field Editor (Checkout Manager) for WooCommerce](https://wordpress.org/plugins/woo-checkout-field-editor-pro/)
