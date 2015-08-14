# Editing template types

![Edit Template Type page](https://github.com/contactlab/contactlab-magento-connect/wiki/image/Edit_Template_Type.png)  
**The Edit Template Type page**

The **Edit Template Type** page allows you to change the settings that are applied to the selected template type. Changes are applied to all templates that are based on the appropriate type.

## Available fields

### Template Type Information panel

#### Template type name  
The name of the template type.  

#### Code of template type  
For example, WISHLIST, CART or GENERIC. If you create your own template type, you can also define a custom template type code. 

#### Is a system defined type  
If a template type is system defined, it cannot be deleted.

#### Enable for Cron execution  
Defines the default Cron execution setting for templates based on this template type.

### Do not disturb values panel  

#### DND period length  
The period of time, in days, over which mailings count towards the **DND max mail number**. See [Do-not-disturb policies](Do-not-disturb-policies) for more details.

#### DND max mail number  
The maximum number of mailings that can be sent to a single recipient within the **DND period length**. See [Do-not-disturb policies](Do-not-disturb-policies) for more details.

If you select a user created template type, you can permanently remove it by clicking the **Delete Template Type** button. If, however, a child template exists, the template type cannot be deleted.

**Note:**  
If you try to edit a system defined template type, you can only change:

- The template type name
- The DND period length
- The DND max mail number

***Next page:***  
[Adding a new template type](Adding a new Template type)

----------

## Related Pages:

- [Template types](Template Types)
- [Adding a new template type](Adding a new Template type)
- [Do-not-disturb policies](Do-not-disturb-policies)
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