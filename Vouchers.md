- [Overview](#overview)
- [Configuration](#configuration)
    - [Default Category](#default-category)
    - [Product Level Selection of Vouchers](#product-level-selection-of-vouchers)
- [Logs and Monitoring](#logs-and-monitoring)
- [Troubleshooting](#troubleshooting)

## Overview

Mollie lets you easily accept payments in your online shop
using Eco, gift and meal vouchers smart choice for boosting sales and satisfying your customers.

You can activate this payment by simply activating the payment method "Vouchers" in your Sylius backend.
The Vouchers should be displayed like one payment method on payment checkout.
Customers can immediately proceed with the checkout.

![Screenshot showing vouchers](img/voucher_payment.png)

## Configuration
Vouchers should be enabled on admin panel in payment-methods

![Screenshot Voucher Config](img/voucher_cofig.png)

`Administration >  Payment methods > Mollie > Edit`

    1. Enabled - YES
    2. Method - Orders API must be used

#### Default Category
First go to ``Product Type`` and add product type

![Product Type](img/product_type.png)

Next go to `Administration >  Payment methods > Mollie > Edit` and set default category to Vouchers

![Global Default Category](img/global_default_category.png)

Select Category - value will be applied to all products in your webshop

If you choose NONE here, you can also assign “Vouchers” value to individual products <br>
If you choose ECO, but want a small amount of products assigned to MEAL, you can set MEAL
on product level and MEAL will override the ECO setting on those select products.

#### Product Level Selection of Vouchers

Go to creating a new product ``Administration > Products > New`` (or edit an existing one). <br>
Then, in the `Product type (required in vouchers)` section, select the appropriate type to assign to the product.


![img.png](img/product_default_category.png)


## Logs and Monitoring
Everything that can go wrong is added as a new log entry in the Sylius Backend Logs and in admin panel.
Most of the time, the responses from the Mollie servers already tell you what the problem is.


## Troubleshooting
If you have any problems by running Vouchers, please view the Sylius Backend Logs to see
if an error happened.
