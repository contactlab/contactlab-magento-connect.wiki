# Template information

![Template information panel](https://github.com/contactlab/contactlab-magento-connect/wiki/image/Template_Information.png)  
**The Template information panel of the Edit Newsletter Template page** 

The **Template information** panel is used to configure the basic settings of the template. According to the selections you make here, other panels are hidden or displayed, and fields may automatically be completed.

## Available fields

### Template Name
Use this field to identify the template in the template list.

### Template Subject
The email subject.

### Sender Name
The name of the sender.

### Sender Email
The email address of the sender.

### Use XML Delivery
If **Yes** is selected, **XML Delivery** is enabled. If disabled, the default Magento behavior is used.

### Store View
The [store view](Configuration) this template will be made available to. Choose **Any** to make it available to all store views.

### Reply to
The address for the reply mail header field.

### Template type
Select the template type:

- Abandoned cart 
- Wishlist remind 
- Generic template

If you select **Abandoned cart** or **Wishlist remind**, the **Customer filter options** panel displays the customer collection-related settings, which are defined in the appropriate recurring email configuration page. You also have the option to automatically activate Cron.

See [Recurring Email – Abandoned Cart](Recurring-Email-Abandoned-Cart) or [Recurring Email – Wishlist Reminder](Recurring-Email-Wishlist-Remind) for more details.

If you select **Generic template**, the **Customer filter options** panel is hidden and Cron is deactivated. See [Generic email campaign](Generic-email-campaign) for more details.

The selected template type is also used to manage the product snippets that are used in the template. See [Template types](Template-Types) for more details.  

### Template (html format)
Defines the template text in html. See [Product templates](Product-templates) for more details.  
  
### Template (text format)
Defines the template text in text format. See [Product templates](Product-templates) for more details.

### Email format type
Allows you to select whether the email will be sent as html, text, or both. 

### Template Styles
Defines the CSS to be used for html.

### Send to test recipients
If **Yes** is selected, the template is used to send test email, Cron is disabled, and you must manually queue the task. See [Tasks page - Manually queuing tasks](Tasks-page-Manually-queuing-tasks) for more details.

***Next page:***  
[Product templates](Product-templates)

----------

## Related Pages:

- [Managing Recurring emails](Managing-Recurring-emails)
- [Product templates](Product-templates)
- [Customer filter options](Customer-filter-options)
- [Cron information](Cron-Information)
- [Template text](Template-text)
- [Preview](Preview)
- [Available attributes](Available-attributes)
- [Debug extraction queries](Debug-extraction-queries)
- [Template types](Template-Types)
- [Generic email campaign](Generic-email-campaign)
- [Tasks page - Manually queuing tasks](Tasks-page-Manually-queuing-tasks)
- [Setup (plug in)](Setup-plug-in)
- [Magento to ContactLab Configuration](Magento-to-ContactLab-Configuration)
- [ContactLab to Magento Configuration](ContactLab-to-Magento-Configuration)
- [Transactional emails](Transactional-emails)
- [Recurring Email](Recurring-Email)
- [Recurring Email – Abandoned Cart](Recurring-Email-Abandoned-Cart)
- [Recurring Email – Wishlist Reminder](Recurring-Email-Wishlist-Remind)

### Other links:
- [Quick Start Guide](Quick-Start-Guide)
- [User Guide](User-Guide)
- [ContactLab Connect Plug-in for Magento Integration](Home)