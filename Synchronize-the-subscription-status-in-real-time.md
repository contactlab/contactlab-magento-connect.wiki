# Synchronize the subscription status in real-time

## ContactLab to Magento

![Subscriber Requests](https://github.com/contactlab/contactlab-magento-connect/wiki/image/Subscriber_Request.png)

**Figure 35: Subscriber requests and subscription status data flow** 

If **Receive subscription states using SOAP calls** has been enabled under **CONTACTLAB** > **Setup** > **SOAP options**, every time a user reviews their account information, Magento checks the subscription status in the ContactLab database with a SOAP call. If the user is not yet included in the  ContactLab database, or if a network error occurs during server communications, the Magento local subscription value is shown.

## Magento to ContactLab

![Subscriber Updates](https://github.com/contactlab/contactlab-magento-connect/wiki/image/Subscriber_Updates.png)

**Figure 36: Subscriber updates and subscription status data flow** 

A user can update their subscription status to subscribe or unsubscribe in the Magento account page. If **Set subscription states using SOAP calls** has been enabled under **CONTACTLAB** > **Setup** > **SOAP options**, a SOAP call to the ContactLab database updates the status of the subscriber.



***Next page:***  
[Managing Recurring emails](Managing Recurring emails)

----------

## Related Pages:

- [SOAP options](SOAP options)
- [Setup (plug in)](Setup (plug in))
- [Magento to ContactLab Configuration](Magento to ContactLab Configuration)
- [ContactLab to Magento Configuration](ContactLab to Magento Configuration)

### Other links:
- [Quick Start Guide](Quick Start Guide)
- [User Guide](User Guide)
- [ContactLab Connect Plug-in for Magento Integration](Home)