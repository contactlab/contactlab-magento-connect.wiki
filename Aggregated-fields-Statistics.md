# Aggregated fields (Statistics)

![Aggregated fields dialog](https://github.com/contactlab/contactlab-magento-connect/wiki/image/MtoC_Agg_Fields_Stats.png)  
**The Aggregated fields (Statistics) dialog on the Magento to ContactLab Configuration page**

The **Aggregated fields (Statistics)** dialog allows you to export newsletter subscriber statistics for two different time periods, for example, daily and weekly.

## Available fields

### First period length
Enter the number of days that should be included in the first statistical calculation.  
If, for example, you enter '7', the first statistical figures include data from the last seven days.

### Second period length
Enter the number of days that should be included in the second statistical calculation.  
If, for example, you enter '30', the second statistical figures include data from the last 30 days.

The following table shows an example of the statistics that are calculated with the settings shown in **Figure 11**:

Statistic        |Meaning                                           
-----------------|---------------------------------------------------
**period1_amount**   | Total number of closed orders during the day.     
**period1_products** | Number of products during the day.                
**period1_orders**   | Number of orders during the day.                  
**period2_amount**   | Total number of closed orders in the last 30 days. 
**period2_products** | Number of products in the last 30 days.            
**period2_orders**   | Number of orders in the last 30 days.              

The following fields are used if the statistic generation process fails:

### Interval between clear statistics attempts
Enter the delay, in minutes, before the system tries to clear the statistics again.

### Number of clear statistics attempts
Enter the number of clear attempts.

### Interval between fill statistics attempts
Enter the delay, in minutes, before the system tries to fill the statistics again.

### Number of fill statistics attempts
Enter the number of fill attempts.

See [Queue options](Queue-options) for more details.

***Next page:***  
[Email template for custom subscriber fields edit](EmailTemplateCustomSubscriber)

----------

## Related Pages:

- [Magento to ContactLab Configuration](Magento-to-ContactLab-Configuration)
- [Setup (plug-in)](Setup-plug-in)
- [Setup (Magento to ContactLab Configuration)](Setup-Magento-to-ContactLab-Configuration)
- [Custom fields](Custom-fields)
- [Email template for custom subscriber fields edit](EmailTemplateCustomSubscriber)
- [Queue parameters](Queue-parameters-Magento-to-ContactLab-Configuration)
- [Newsletter custom block](NewsletterCustomBlock)
- [Cron configuration example](Cron-configuration-example-Magento-to-ContactLab-Configuration)
- [ContactLab to Magento Configuration](ContactLab-to-Magento-Configuration)
- [Transactional emails](Transactional-emails)
- [Recurring Email](Recurring-Email)
- [Recurring Email – Abandoned Cart](Recurring-Email-Abandoned-Cart)
- [Recurring Email – Wishlist Reminder](Recurring-Email-Wishlist-Remind)

### Other links:
- [Quick Start Guide](Quick-Start-Guide)
- [User Guide](User-Guide)
- [ContactLab Connect Plug-in for Magento Integration](Home)