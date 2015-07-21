# SOAP options

![SOAP options dialog](https://github.com/contactlab/contactlab-magento-connect/wiki/image/Setup_SOAP_Options.png)

**Figure 5: The SOAP options dialog on the ContactLab Setup page**

The **SOAP options** dialog allows you to enable or disable synchronous calls to ContactLab, to:

- Retrieve the status of a customer subscription from the ContactLab database  
  or:
- Set the status of a customer subscription in the ContactLab database 

## Available fields

### Receive subscription states using SOAP calls 
If **Yes** is selected, the subscription statuses are received using SOAP calls. 
If enabled and a customer requests their account page, the subscription status is retrieved from the remote ContactLab database with a SOAP call. 

### Set subscription states using SOAP calls  
If **Yes** is selected, the subscription statuses are set in the remote ContactLab database using SOAP calls.  

### Interval between synchronous subscription state update attempts
Enter how long, in minutes, the system should wait before retrying an update, in the event of a failed attempt. The update request is stored in the queue in the meantime.

### Total number of synchronous subscription state update attempts
Enter the number of times the system should retry, in the event of a failed attempt.

The SOAP operation runs synchronously within the http request.

See [Queue options](Queue options) for more details.

***Next page:***  
[Behavior](Behavior)

----------

## Related Pages:

- [Setup](Setup (plug in))
- [General](General)
- [File Transfer configuration](File Transfer Configuration)
- [SOAP configuration](SOAP configuration)
- [Behavior](Behavior)
- [Error notify email](Error notify email)
- [Cron configuration example](Cron configuration example (Setup))
- [Magento to ContactLab Configuration](Magento to ContactLab Configuration)
- [ContactLab to Magento Configuration](ContactLab to Magento Configuration)
- [Transactional emails](Transactional emails)
- [Recurring Email](Recurring Email)
- [Recurring Email – Abandoned Cart](Recurring Email – Abandoned Cart)
- [Recurring Email – Wishlist Remind](Recurring Email – Wishlist Remind)

### Other links:
- [Quick Start Guide](Quick Start Guide)
- [User Guide](User Guide)
- [ContactLab Connect Plug-in for Magento Integration](Home)