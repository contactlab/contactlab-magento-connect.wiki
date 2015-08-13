# Debug extraction queries

In a production environment, Cron executed recurring email is sent automatically. During set-up, you can set the debug option to check that the data extraction filters are working.

![Debugging data extraction](https://github.com/contactlab/contactlab-magento-connect/wiki/image/Debug_Extraction.png)  
**Debugging data extraction** 

If the debug has been enabled under **Setup** > **General** > **Enable debug**, go to **Newsletter** > **ContactLab** > **Tasks** and click **Scan templates** on the **Recurring email** panel. The list of filters displays for each **XML Delivery** template and enabled store, together with the number of customers before and after applying the filter.

If you enter an email address in the **Debug an email address** field on the the **Recurring email** panel, the system limits the extraction query to the relevant address. This helps you to identify which filter has excluded the address from the possible recipients.

***Next page:***  
[Template types](Template Types)

----------

## Related Pages:

- [Managing Recurring emails](Managing Recurring emails)
- [Template information](Template information)
- [Product templates](Product templates)
- [Customer filter options](Customer filter options)
- [Cron information](Cron information)
- [Template text](Template text)
- [Preview](Preview)
- [Available attributes](Available-attributes)
- [Setup (plug in)](Setup (plug in))
- [Magento to ContactLab Configuration](Magento to ContactLab Configuration)
- [ContactLab to Magento Configuration](ContactLab to Magento Configuration)
- [Transactional emails](Transactional emails)
- [Recurring Email](Recurring Email)
- [Recurring Email – Abandoned Cart](Recurring Email – Abandoned Cart)
- [Recurring Email – Wishlist Reminder](Recurring Email – Wishlist Remind)

### Other links:
- [Quick Start Guide](Quick Start Guide)
- [User Guide](User Guide)
- [ContactLab Connect Plug-in for Magento Integration](Home)