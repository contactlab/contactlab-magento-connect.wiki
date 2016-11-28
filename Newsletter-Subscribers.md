# Newsletter Subscribers page

![Newsletter Subscribers page](https://github.com/contactlab/contactlab-magento-connect/wiki/image/Newsletter_Subscribers.png)  
**The Newsletter Subscribers page**  

You can view the **Newsletter Subscribers** page by selecting **Newsletter** > **Newsletter Subscribers** in the **Magento Admin Panel** main menu. The **Newsletter Subscribers** page includes information about each user and, for example, whether they are a guest or a customer.  

The Contactlab plug-in modifies the standard **Newsletter Subscribers** page, to include further subscriber information fields, in addition to the existing customer-related ones. These fields are managed by a specially-designed table and allow other details, besides the email address, to be stored. None of the new fields are mandatory.  

## Available fields

In the following list, the additional fields are shown in **bold**. Details of the field type and, if applicable, the maximum number of characters, are shown in parentheses.  

- ID  
- Email  
- Type (Guest or Customer)  
- **First Name** (text, 255 characters max.)  
- **Last Name** (text, 255 characters max.)  
- **Date of Birth** localized date)  
- **Gender** (text, 10 characters max.)  
- ***Country*** (text, 255 characters max.)  
- **City** (text, 255 characters max.)  
- **Zip Code** (text, 10 characters max.)  
- **Address** (text, 255 characters max.)  
- **Landline Phone** (text, 12 characters max.)  
- **Mobile Phone** (text, 12 characters max.)  
- **Company** (text, 255 characters max.)  
- **Privacy Terms Agreement** (boolean)  
- **Custom info 1** (text, 255 characters max.)  
- **Custom info 2** (text, 255 characters max.)  
- **Notes** (text, 255 characters max.)  
- Customer First Name  
- Customer Middle Name  
- Customer Last Name  
- Status  
- Website  
- Store  
- Store View  

## Subscriber registration

When someone registers as a new customer and subscribes to the newsletter at the same time, their details are added to the **Newsletter Subscribers** page. The **First name** and **Last name** fields are set to the same value as the corresponding **Customer First Name** and **Customer Last Name** field.  

If an existing newsletter subscriber registers as a customer using the same email address, the appropriate subscriber details are added to the relevant customer-related fields.  

If a user attempts to subscribe to the newsletter with an existing email address, an error message is displayed.  

***Next page:***  
[Additional newsletter subscriber fields](NLFields)  

----------

## Related Pages:

- [Additional newsletter subscriber fields](NLFields)  
- [Newsletter subscribers export format](Newsletter-subscribers-export-format)

### Other links:
- [Quick Start Guide](Quick-Start-Guide)
- [User Guide](User-Guide)
- [Contactsend Connect plug-in for Magento integration](Home)