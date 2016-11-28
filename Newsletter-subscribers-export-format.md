# Newsletter subscribers export format

## XML document root

![Export Subscriber](https://github.com/contactlab/contactlab-magento-connect/wiki/image/Export_Subscriber.png)    
**An XML document root used to export a newsletter subscriber**

The example shows an XML document root used to export a newsletter subscriber. The root tree consists of the main data for an individual customer.

If a newsletter subscriber is not a customer, the relevant XML document root only contains the subscriber email. The other tags are left empty.

## Billing and shipping address data

![Billing and Shipping](https://github.com/contactlab/contactlab-magento-connect/wiki/image/Billing_Shipping.png)  
**Customer billing and shipping address data**

The example shows the billing and shipping address data for an individual customer, which is added to the XML document root.  
  
If the customer has either a billing or shipping address, or both, the data is added. If address data does not exist for the customer, the XML tags are left empty.

## Website specific data

![Web Specific](https://github.com/contactlab/contactlab-magento-connect/wiki/image/Web_Specific.png)  
**Website specific data for a customer**

If a newsletter subscriber has a customer account, Website specific data, such as the store, Website, group and language, are added to the XML document root. If the newsletter subscriber does not have a customer account, the tags are left empty.

## Transactional data

![Transactional Data](https://github.com/contactlab/contactlab-magento-connect/wiki/image/Transactional_Data.png)  
**Transactional data for a customer**

If customer has transactional data associated with their account, the data is added to the XML document root.

## Optional custom fields

![Optional Custom Fields](https://github.com/contactlab/contactlab-magento-connect/wiki/image/Optional_Custom_Fields.png)  
**Optional custom fields for a customer**

If custom fields are defined and activated, and the newsletter subscriber also has a customer account, the data is added to the XML document root. In this example, three fields have been used. See [Custom fields](Custom-fields) for more details. 

***Next page:***  
[View logs](View-logs)

----------

## Related Pages:

- [Cron configuration](Cron-configuration)  
- [Custom fields](Custom-fields)  
- [View logs](View-logs)  
- [Newsletter Subscribers](Newsletter-Subscribers)  
- [Additional newsletter subscriber fields](NLFields)

### Other links:
- [Quick Start Guide](Quick-Start-Guide)
- [User Guide](User-Guide)
- [Contactsend Connect plug-in for Magento integration](Home)