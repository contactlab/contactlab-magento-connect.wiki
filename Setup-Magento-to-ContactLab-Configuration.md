# Setup

![Setup dialog](https://github.com/contactlab/contactlab-magento-connect/wiki/image/MtoC_Setup.png)  
**The Setup dialog on the Magento to ContactLab Configuration page**

The **Setup** dialog allows you to enable the **ContactLab Subscribers** module, and complete the basic Magento to ContactLab configuration tasks.

## Available fields

### Enable
If **Yes** is selected, the **ContactLab Subscribers** module is enabled.

### Export filename
You must set the file name for newsletter subscriber export operations.  
The file name format should be, for example, `filename_(Ymd).xml`.  
You can also include a user-formatted date (Ymd) in the file name. The date format should be the same as the one required for the PHP date function. See [http://php.net/manual/it/function.date.php](http://php.net/manual/it/function.date.php) for more details.

### Export shipping address
If **Yes** is selected, the shipping address for each customer who subscribes to the newsletter is exported. If a customer does not have a shipping address, an empty XML tag is created. 

### Export billing address
If **Yes** is selected, the billing address for each customer who subscribes to the newsletter is exported. If a customer does not have a billing address, an empty XML tag is created. 

### Export policy
There are three options that determine the subscriber data that is exported:
- Always all subscribers 
- All subscribers only for the next export 
- Only modified subscribers since last export
  - If selected, the last export date can be modified to re-export these subscribers 

See [Export operation details](Export-operation-details) for more information.

### Last export date and time
Displays the last export date and time, which is automatically updated after every export. You can modify this field to force any subscriber data that has changed since the last export to be re-exported. 

### Always export non-subscribed users
Selected by default, so that customers who have not subscribed to the newsletter are exported along with with subscribers. If **No** is selected, only customers who are subscribers are exported.  
  
**Note:**  
Customers who are not newsletter subscribers should be exported so that they can be flagged to receive service communications emails.

### Reset export dates before next export
Mainly used during set-up operations. Only available if debug is enabled. See [General](General) for more details.  
If **Yes** is selected, every exported record is regarded as new during the next export job and the **_cls** field is always exported as a result. 

### Check UK table consistency before every export
There are three options available: 
- No 
- Only check
- Check and repair

Checks the consistency of the UK table after every export. If the UK table is inconsistent, the export process does not start. 
 
**Note:**  
Checking the UK table may slow down the export process.

### Enable import execution after export
If **Yes** is selected, a SOAP call is configured to instruct the ContactLab platform to start the import process, once the export process is complete and the file has been copied to the destination server.

### Subscribed flag name
This is the __cls*N* flag name of the Contact table in the ContactLab database. By default, it is set to **__cls1**, but it can be changed if required.

### Remote path for export
The default setting is **incoming/updater**.

### DataUpdater configuration ID
Provided to you when you set-up ContactLab (*ID DataUpdater*).

### Source identifier
Provided to you when you set-up ContactLab (*ID DB*).

### WebFormCode
Provided to you when you set-up ContactLab.

### Memory limit
Defined by the PHP environment (the *php.ini* or *.htaccess* file). However, this setting is often too low to allow some of the more complex Magento to ContactLab processes to be completed.

Your system administrator can set a memory limit value in this field, which overrides the system default.  
  
***IMPORTANT:***  
Specify the number of bytes (for example, 1048576 = 1 megabyte), or use a shorthand value, such as **1M**, as described in: [http://php.net/manual/en/faq.using.php#faq.using.shorthandbytes](http://php.net/manual/en/faq.using.php#faq.using.shorthandbytes)

***Next page:***  
[Custom fields](Custom-fields)

----------

## Related Pages:

- [Magento to ContactLab Configuration](Magento to ContactLab Configuration)
- [Custom fields](Custom-fields)
- [Aggregated fields (Statistics)](Aggregated-fields-Statistics)
- [Email template for custom subscriber fields edit](EmailTemplateCustomSubscriber)
- [Queue parameters](Queue-parameters-Magento-to-ContactLab-Configuration)
- [Newsletter custom block](NewsletterCustomBlock)
- [Cron configuration example](Cron-configuration-example-Magento-to-ContactLab-Configuration)
- [ContactLab to Magento Configuration](ContactLab-to-Magento-Configuration)
- [Setup (plug in)](Setup-plug-in)
- [Transactional emails](Transactional-emails)
- [Recurring Email](Recurring-Email)
- [Recurring Email – Abandoned Cart](Recurring-Email-Abandoned-Cart)
- [Recurring Email – Wishlist Reminder](Recurring-Email-Wishlist-Remind)

### Other links:
- [Quick Start Guide](Quick-Start-Guide)
- [User Guide](User-Guide)
- [ContactLab Connect Plug-in for Magento Integration](Home)