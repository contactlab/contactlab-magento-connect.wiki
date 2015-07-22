# Cron configuration

To configure Cron jobs, edit the **local.xml** file in the **app/etc** folder of your Magento installation and insert lines similar to the following, with the appropriate values:

    <contactlab_subscribers_export_subscribers>
        <schedule> 
            <cron_expr>0,30 * * * *</cron_expr>
        </schedule>
        <run> 
            <model>contactlab_subscribers/cron::addExportSubscribersQueue</model>
        </run>
        <store>1</store>
    </contactlab_subscribers_export_subscribers>
    <contactlab_subscribers_import_subscribers>
        <schedule>
            <cron_expr>30 02 * * *</cron_expr>
        </schedule>
        <run>
            <model>contactlab_subscribers/cron::addImportSubscribersQueue</model>
        </run>
    </contactlab_subscribers_import_subscribers>

Using the same syntax as the GNU/Linux *crontab*, specify in the **cron_expr** tag how often and when the job will start. In this example:

- The export of subscribers is scheduled every 30 minutes, throughout the day
- The import operation is performed every day at 2:30 a.m.

**Note:**  
The optional **store** tag with the value 1, ensures that the subscribers export is only generated for the store with the ID: 1.

You can review the Cron configuration on the [Cron configuration check](Cron configuration check) page.

***Next page:***  
Quick Start Guide: [User Guide](User Guide)  
User Guide: [Queue options](Queue options)

----------

## Related Pages:

- [Configuration](Configuration)
- [Cron configuration example (Setup)](Cron configuration example (Setup))
- [Cron configuration example (Magento to ContactLab Configuration)](Cron configuration example (Magento to ContactLab Configuration))
- [Cron information](Cron information)
- [Cron configuration check](Cron configuration check)

### Other links:
- [Quick Start Guide](Quick Start Guide)
- [User Guide](User Guide)
- [ContactLab Connect Plug-in for Magento Integration](Home)