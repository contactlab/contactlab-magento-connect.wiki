# Cron configuration example

![Cron configuration example dialog](https://github.com/contactlab/contactlab-magento-connect/wiki/image/Setup_Cron_Config.png)  
**The Cron configuration example dialog on the Contactlab Setup page**

Magento allows you to schedule custom tasks, in XML format, in a similar way to the UNIX Cron tab style. A selection of Cron jobs are already configured:

-   Run the queue every minute
-   Clear older completed tasks from the queue
-   Send an alert email if an error occurs during data exchange
-   Scan Recurring Email templates, to check for pending abandoned cart or wishlist reminder emails

Two other Cron jobs should be configured manually:

-   Start the daily export of newsletter subscriptions
-   Import daily unsubscribe data from Contactlab

See [Cron configuration](Cron-configuration) for the configuration details related to these two jobs. You can review the Cron configuration on the [Configuration Check](Configuration-check) page.

***Next page:***  
[Magento to Contactlab Configuration](Magento-to-ContactLab-Configuration)

----------

## Related Pages:

- [Setup](Setup-plug-in)
- [General](General)
- [File Transfer configuration](File-Transfer-Configuration)
- [SOAP configuration](SOAP-configuration)
- [SOAP options](SOAP-options)
- [Behavior](Behavior)
- [Error notification email](Error-notify-email)
- [Magento to Contactlab Configuration](Magento-to-ContactLab-Configuration)
- [Contactlab to Magento Configuration](ContactLab-to-Magento-Configuration)
- [Transactional emails](Transactional-emails)
- [Recurring Email](Recurring-Email)
- [Recurring Email – Abandoned Cart](Recurring-Email-Abandoned-Cart)
- [Recurring Email – Wishlist Reminder](Recurring-Email-Wishlist-Remind)
- [Cron configuration](Cron-configuration)
- [Configuration Check](Configuration-check)

### Other links:
- [Quick Start Guide](Quick-Start-Guide)
- [User Guide](User-Guide)
- [Contactsend Connect plug-in for Magento integration](Home)