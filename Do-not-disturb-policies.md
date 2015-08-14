# Do-not-disturb policies

The Do-not-disturb (DND) policies define when and whether repeat emails are sent to customers. The policies are determined by the **DND period length** and **DND max mail number** settings for the appropriate template type, which are applied to all the relevant child templates. 

The **DND period length** and **DND max mail number** settings are combined to filter the relevant emails added to the queue. The filter removes all customers that in the last **X** days (where **X** is the **DND period length**) have already been sent **Y** mails (where **Y** is the **DND max mail number**). 

For example, if a template type has a **DND period length** of 30 and a **DND max mail number** of 2, no further emails are sent to any customer who has already received two mails using the same template type in the last month. 

The system also ensures that there is no mail of the same type for the same customer in the queue, which is scheduled to be sent at the same time.

***Next page:***  
[ContactLab Connect Plug-in for Magento Integration](Home)

----------

## Related Pages:

- [Template types](Template Types)
- [Editing template types](Editing Template Types)
- [Adding a new template type](Adding a new Template type)
- [Managing Recurring emails](Managing Recurring emails)
- [Template information](Template information)
- [Product templates](Product templates)
- [Template text](Template text)
- [Available attributes](Available-attributes)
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