# Additional newsletter subscriber fields

This feature enables you to add attributes for **Guest** (non-customer) newsletter subscribers. You can then capture further information, in addition to the email address, in the following fields:  

- first_name  
- last_name  
- company  
- gender  
- dob  
- privacy_accepted  
- custom_1  
- custom_2  
- country  
- city  
- address  
- zip_code  
- phone  
- cell_phone  
- notes  

The resulting data is saved in the **contactlab_subscribers_newsletter_subscriber_fields** table, which replaces the standard Magento **newsletter_subscriber** table on a one-for-one basis.  

## Layout changes 

The appropriate front-end additions and layout changes are needed, to ensure that these new fields can be populated:  

1. A modified subscription form, which includes the additional fields, is required to replace the standard subscription form.  
1. According the needs of your site, a form is required where guest subscribers can enter their email address, to receive a link to a further page, which enables them to edit their data.  
1. The appropriate data editing page, which the link can point to, is also needed.  

Entries that point to all of the forms that are required for these layout updates, have already included in ***app/design/frontend/base/default/layout/ContactLab/subscribers.xml***  

**Example:**  

The two sections shown in the following example would normally appear as one continuous XML file. They have been separated here, to help explain the changes that have been made.  

```
xml
<?xml version="1.0" encoding="UTF-8"?>
            <layout version="0.1.0">
                <default>
                    <reference name="footer">
                        <remove name="footer.newsletter"/>
                        <block type="contactlab_subscribers/newsletter_subscribers_subscribe" name="contactlab.newsletter"
                               template="contactlab/subscribers/newsletter/subscribers/subscribe.phtml"/>
                        <block type="contactlab_subscribers/newsletter_subscribers_modify" name="contactlab.newsletter.modify"
                               template="contactlab/subscribers/newsletter/subscribers/modify.phtml"/>
                    </reference>
                    <reference name="left">
                        <remove name="left.newsletter"/>
                        <block type="contactlab_subscribers/newsletter_subscribers_subscribe" name="contactlab.newsletter"
                               template="contactlab/subscribers/newsletter/subscribers/subscribe.phtml"/>
                        <block type="contactlab_subscribers/newsletter_subscribers_modify" name="contactlab.newsletter.modify"
                               template="contactlab/subscribers/newsletter/subscribers/modify.phtml"/>
                    </reference>
                </default>
```

In this section, the standard footer block entries (for Magento 1.9 and later) and the standard sidebar block entries (for earlier versions of Magento), have been removed. They have been replaced by entries that point to the forms described above, in 1. (the modified subscription form) and 2. (the email link request form).  

```
                <contactlab_subscribers_edit_index>
                    <reference name="root">
                        <reference name="left">
                            <remove name="contactlab.newsletter"/>
                            <remove name="contactlab.newsletter.modify"/>
                        </reference>
                        <reference name="content">
                            <block type="contactlab_subscribers/newsletter_subscribers_update" name="contactlab.newsletter.content"
                                   template="contactlab/subscribers/newsletter/subscribers/update.phtml"/>
                        </reference>
                    </reference>
                </contactlab_subscribers_edit_index>
            </layout>
```

This section points to the form layout described in 3. above (the data editing page).  

**Note:**  
All of these links in the XML file, as well as the *.phtml files that are used for rendering, will in most instances, need to be customized according to the requirements of your site.  

## Mail notification  

Any email that is to be sent to a **Guest** newsletter subscriber to invite them to modify their data, can be created in Magento, using the email template setup tools. Click **System** > **Configuration**, then in the sidebar, under **Contactlab**, select **Magento to Contactlab Configuration** > **Email template for custom subscriber fields edit** to proceed.  

***Next page:***  
[Contactsend Connect plug-in for Magento integration](Home)  

----------

## Related Pages:

- [**Newsletter Subscribers**](Newsletter-Subscribers)  

### Other links:
- [Quick Start Guide](Quick-Start-Guide)  
- [User Guide](User-Guide)  
- [Contactsend Connect plug-in for Magento integration](Home)  