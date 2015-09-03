# DataExporter

**DataExporter** is used to export unsubscribe requests from ContactLab to Magento. In Magento, this task is called **Subscribers Import**. This operation can be done with Cron, or on demand.  
  
*Only unsubscribe requests made using the Contactlab platform are exported.* 

**Note:**  
An unsubscribe event is ignored during a Magento import job if the subscription status is changed after the the export file is created.

## DataExporter on demand

Use DataExporter on demand when you need to manually import the unsubscribe flags from ContactLab to Magento. 

Magento checks the Subscriber Data Exchange status, copies the xml data file, parses it, then imports the data into the Newsletter table. If the Subscriber Data Exchange is busy, the job will be queued and repeated later.

## DataExporter using Cron

ContactLab allows you to schedule DataExporter. Because this operation is always incremental, the Subscriber Import operation has to be configured in Magento using the appropriate timing, so that it is run at the end of the DataExporter job.

***Next page:***  
[ContactLab Connect Plug-in for Magento Integration](Home)

----------

## Related Pages:

- [ContactLab to Magento Configuration](ContactLab-to-Magento-Configuration)
- [Magento to ContactLab Configuration](Magento-to-ContactLab-Configuration)
- [Cron information](Cron-Information)

### Other links:
- [Quick Start Guide](Quick-Start-Guide)
- [User Guide](User-Guide)
- [ContactLab Connect Plug-in for Magento Integration](Home)