# Tasks page - Manually queuing tasks

![Manual Operations panels](https://github.com/contactlab/contactlab-magento-connect/wiki/image/Tasks_Manual_Panels.png)

**Figure 26: The Manual Operations panels on the Tasks page**


The **Tasks** page includes three panels that control a range of manual operations:

- Import/export subscribers
- Recurring email
- UK table

Operations are queued using Cron during normal operations. Manual operations should be only used during set-up activities.

**Note:**  
Every operation in the task queue is intended to be run by the Magento Cron. If there is no Cron configured, the task has to be run manually by your system administrator, using **Run now** in the **Actions** column.

## Import/export subscribers
Manually queue import, export and statistics update tasks.

### Available buttons

#### Queue Subscribers import job 
Import subscribers immediately.

#### Queue Subscribers export job
Export subscribers immediately.

#### Fill statistics
Truncate the statistics table and recalculate the whole table. Carry out this operation before the first export, or when the statistics configuration is changed. See [Aggregated fields (Statistics)](Aggregated fields (Statistics)) for more details.

## Recurring email

### Available buttons

#### Scan templates
Manually scan every configured **Abandoned Cart** and **Wishlist Remind** template. See [Debug extraction queries](Debug extraction queries) for more details.

## UK table
Carry out **UK table** management tasks. See [UK table](UK table) for more details.

## Available buttons

### Truncate unique Keys
Completely remove all the associated UK records. After this operation, you must queue a **UK table** update task.

### Check unique Keys
Check the integrity of the **UK table**. If errors are found, queue a **UK table** update task.

### Update unique Keys
Queue a **UK table** update task.

**Note:**  
Every reset operation needs to be agreed with ContactLab customer support.

***Next page:***  
[Newsletter subscribers export format](Newsletter subscribers export format)

----------

## Related Pages:

- [Aggregated fields (Statistics)](Aggregated fields (Statistics))
- [Debug extraction queries](Debug extraction queries)
- [UK table](UK table)
- [Tasks page - Managing the task queue](Tasks page Managing the task queue)
- [Events page](Events page)
- [Task management](Task management)
- [Queue parameters (Magento to ContactLab Configuration)](Queue parameters (Magento to ContactLab Configuration))
- [Manage Queue](Manage Queue)
- [Queue parameters (Transactional emails)](Queue parameters (Transactional emails))
- [XML Delivery Queue](XML Delivery Queue)
- [Queue options](Queue options)


### Other links:
- [Quick Start Guide](Quick Start Guide)
- [User Guide](User Guide)
- [ContactLab Connect Plug-in for Magento Integration](Home)