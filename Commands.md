This is a list of all available CLI commands.

To start a command please execute it like with the following line (sample command)

<code>php bin/console mollie:send-payment-link </code>


| Command |Description | Additional info |
| --- | --- | --- |
| <code>mollie:send-payment-link</code> | On this command the emails with abandoned payment link will be send | |
| <code>mollie:subscription:begin-processing</code> | On this command the subscriptions are being marked as "ready to process" which is required for <code>subscription</code> based orders. | _This should be run as CRON command, every minute_ |
| <code>mollie:subscription:process</code> | On this command process the subscriptions that are being marked as "ready to process" which will result in creating new orders and payments. | _This should be run as CRON command, every minute_ |


