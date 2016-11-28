# Export operation details

There are two types of export:

- Full export
- Incremental export 

Full export is used for the first export, during the initial setup, or in  a production environment, if the Magento site has a small number of customers. Full export can also be used after global policy changes, for example, statistical detail updates. Otherwise, Incremental export should be used.

## Full export

In Full export mode, every record is exported, regardless of the last modified date and time.  
  
**Note:**  
Normally, the subscription flag entry is only synchronized the first time a customer is exported. This is done to avoid overwriting the Contactsend subscription status. To re-synchronize the status of all customers and/or guest subscribers, set **Magento to Contactlab Configuration** > **Setup** > **Reset export dates before next export** to **Yes**. This ensures that the Contactsend status is overwritten with the current Magento status.

## Incremental export

In Incremental export mode, only customer or guest subscriber records that have been modified, added, or deleted since last export are synchronized. For example, if a customer changes their subscription status, it is included in the next incremental export.

***Next page:***  
[UK table](UK-table)

----------

## Related Pages:

- [Setup (Magento to Contactlab Configuration)](Setup-Magento-to-ContactLab-Configuration)
- [UK table](UK-table)

### Other links:
- [Quick Start Guide](Quick-Start-Guide)
- [User Guide](User-Guide)
- [Contactsend Connect plug-in for Magento integration](Home)