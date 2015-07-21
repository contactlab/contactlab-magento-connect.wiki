# The first export

Follow this series of steps to carry out your first Magento/ContactLab export.

## Pre-export checklist

Carry out these checks, before starting the export process:

### Setup configuration settings 

Do the following:

1. Open the  **ContactLab** > **Setup** page. 
2. Check the settings in the **File Transfer configuration** dialog and the **SOAP configuration** dialog

See [Setup](Setup (plug in)) for more details.

### UK table status

Do the following:

1. Open the **Newsletter** > **ContactLab** > **Tasks** page in the **Magento Admin Panel** main menu.
2. Click **Check unique Keys** on the **UK table** panel, positioned towards the bottom of the **Tasks** page.
3. If any errors are found, click **Update unique Keys** to queue a **UK table** update task.

See **UK table** under [Tasks page - Manually queuing tasks](Tasks page Manually queuing tasks) for more details.

### Statistics

Do the following:

1. Open the **Newsletter** > **ContactLab** > **Tasks** page in the **Magento Admin Panel** main menu.
2. Click **Fill statistics** on the **Import/export subscribers** panel, positioned towards the bottom of the **Tasks** page

See **Import/export subscribers** under [Tasks page - Manually queuing tasks](Tasks page Manually queuing tasks) for more details.

### Export configuration

Do the following:

1. Open the **ContactLab** > **Magento to ContactLab Configuration** > **Setup** dialog.
2. In the **Enable** field, check that **Yes** is selected to enable export operations.
3. Check the settings used for the **Export shipping address** and **Export billing address** fields.
4. Set the **Export policy** field to **All subscribers only for the next export**. 
5. Check the setting used for the **Always export non-subscribed users**. 
6. Set the **Reset export dates before next export** field to **Yes**.

See [Magento to ContactLab Configuration](Magento to ContactLab Configuration) for more details.

## Queue and run the export

![Import/export subscribers panel](https://github.com/contactlab/contactlab-magento-connect/wiki/image/Import_Export_Panel.png)

**Figure 32: The Import/export subscribers panel on the Tasks page** 

To manually queue the export, do the following:

1. Open the **Newsletter** > **ContactLab** > **Tasks** page in the **Magento Admin Panel** main menu.
2. Click **Queue Subscribers export job** on the **Import/export subscribers** panel, positioned towards the bottom of the **Tasks** page.

To run the export if Cron has not been configured for Magento: 

- Locate the row containing the queued task in the **Tasks** table and click **Run now** in the **Actions** column.

Once the task is complete, check the status by clicking the corresponding row in the **Tasks** table to open the **Events** page.

![Events page](https://github.com/contactlab/contactlab-magento-connect/wiki/image/Events.png)

**Figure 33: The Events page** 

See [Tasks page - Managing the task queue](Tasks page Managing the task queue), [Events page](Events page) and [Tasks page - Manually queuing tasks](Tasks page Manually queuing tasks) for more details.

## Retrying a failed export

If an export fails, do the following:

1. Identify and correct the cause of the error. 
1. Open the **ContactLab** > **Magento to ContactLab Configuration** > **Setup** dialog.
2. Set the **Export policy** field to **All subscribers only for the next export**. 
3. Check the setting used for the **Always export non-subscribed users**. 
4. Set the **Reset export dates before next export** field to **Yes**. 
5. Remove any other export task from the queue.
6. Manually queue the export again and if there is no Cron, click **Run now**.

***Next page:***  
Quick Start Guide: [Cron configuration](Cron configuration)  
User Guide: [Synchronize the subscription status in real-time](Synchronize the subscription status in real time)

----------

## Related Pages:

- [Setup](Setup (plug in))
- [Magento to ContactLab Configuration](Magento to ContactLab Configuration)
- [ContactLab to Magento Configuration](ContactLab to Magento Configuration)
- [Transactional emails](Transactional emails)
- [Recurring Email](Recurring Email)
- [Recurring Email – Abandoned Cart](Recurring Email – Abandoned Cart)
- [Recurring Email – Wishlist Remind](Recurring Email – Wishlist Remind)
- [Cron configuration](Cron configuration)
- [Tasks page - Managing the task queue](Tasks page Managing the task queue)
- [Tasks page - Manually queuing tasks](Tasks page Manually queuing tasks)

### Other links:
- [Quick Start Guide](Quick Start Guide)
- [User Guide](User Guide)
- [ContactLab Connect Plug-in for Magento Integration](Home)