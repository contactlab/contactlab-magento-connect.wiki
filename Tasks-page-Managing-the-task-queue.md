# Tasks page - Managing the task queue
The task queue can be monitored and managed by selecting **Newsletter** > **ContactLab** > **Tasks** in the **Magento Admin Panel** main menu.

## Task queue operations

![Tasks page](https://github.com/contactlab/contactlab-magento-connect/wiki/image/Tasks.png)

**Figure 24: The Tasks page**

The **Tasks** page displays a list of queued tasks. You can:

- View all queued tasks
- Filter the list

To filter the list:

1. Use the fields in the row beneath the column titles, highlighted in blue, to enter or select the filter criteria
2. Click **Search** to filter the tasks.
3. Click **Reset Filter** to display all tasks.

Each row includes:

-   The task ID 
-   The task code  
For example: ExportSubscribersTask
-   The creation date and time
-   The date and time for the next planned run
-   The associated store
-   A description of the task  
   A percent completed field displays for long tasks.
-   The current number of retries and the maximum number of retries
-   The task name
-   The status
-   A set of actions that can be carried out: 
 -   For each individual row  
   The availability of each action depends upon the status of the row. For example, you can only select **delete task** or **retry** for **closed** actions. Unavailable actions appear gray. 
 -    For all selected rows (bulk actions) 

The following actions are available, listed in the order that they appear in the **Actions** column:

*Tip:*
Hover your mouse over each icon in the **Actions** column for a description.

- **Cancel task**  
Stops the task from running. 
- **Delete task**  
Removes the task from the queue.
- **Suspend task**  
Pauses a running task.
- **Unsuspend task**  
Restarts a running task after it has been paused.
- **Retry**  
Runs a failed export task again.
- **Run now**  
The task is started.

If you click a task row, the **Events** page displays. This includes the details of all events related to the selected task.

***Next page:***  
[Tasks page - Manually queuing tasks](Tasks page Manually queuing tasks)  
[Events page](Events page)

----------

## Related Pages:

- [Tasks page - Manually queuing tasks](Tasks page Manually queuing tasks)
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