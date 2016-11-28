# Template text

The template text syntax is the same as that used for the standard Magento template. See the Magento documentation for more details. 

The following is an example of dynamic content:

    {{var obj.getAttribute()}}

## General attributes and objects

There are two specific objects in Contactsend **XMLDelivery** templates - **subscriber** and **products**. These contain the attributes for each customer or subscriber and the associated product data. The following are examples of these two objects:

    {{var subscriber.getUnsubscriptionLink()}}

    {{var subscriber.getCustomerFirstname()}}

    [...]

    {{var subscriber.getCustomerDob()}}

The following attribute has been added by the plug-in to the subscriber object:

    {{var subscriber.getProductsNumber()}}

This includes the number of products in the basket for the customer being processed.

### Including product snippets in the template

In the **Template** field of the [Template information](Template-information) panel, you can link to and include one or more product snippets that relate, for example, to each item in an abandoned cart. The following illustrates the syntax used:  

    {{var products.getProduct1()}}

    {{var products.getProduct2()}}

    [...]

    {{var products.getProductX()}}

The relevant products in the cart are subsequently sorted first by price, then by product, with `getProduct1` returning the most expensive product in the cart. 

You can insert as many products in the template as you require. If the cart only contains a selection of those products included in the template, the subsequent mail will only incorporate the appropriate ones. For example, if the template includes `getProduct1` to `getProduct10`, but the cart for a customer only contains four items, then the resulting abandoned cart email only covers the four products.  

In the [Product template fields](Product-templates), you can define up to five product snippets to be included in the email, and select the default snippet. 

If all five product snippets are defined, `getProduct1` uses **Product template nr 1**, `getProduct2` uses **Product template nr 2** and so on, through to `getProduct5`, which uses **Product template nr 5**. If there are more than five products included in the **Template** field of the [Template information](Template-information) panel, then each subsequent product (`getProduct6`... `getProductN`) uses the default product snippet.  

## Product snippets

The following are examples of how product attributes are used in product snippets. Attribute names depend on the Magento attribute set, as there may be user-defined attributes:

    {{var product.getSku()}}

    {{var product.getName()}}

    [...]

    {{var product.getQty()}}

See [Available attributes](Available-attributes) for more about the attributes you can use.

***Next page:***  
[Preview](Preview)

----------

## Related Pages:

- [Managing Recurring emails](Managing-Recurring-emails)
- [Template information](Template-information)
- [Product templates](Product-templates)
- [Customer filter options](Customer-filter-options)
- [Cron information](Cron-Information)
- [Preview](Preview)
- [Available attributes](Available-attributes)
- [Debug extraction queries](Debug-extraction-queries)
- [Template types](Template-Types)
- [Setup (plug in)](Setup-plug-in)
- [Magento to Contactlab Configuration](Magento-to-ContactLab-Configuration)
- [Contactlab to Magento Configuration](ContactLab-to-Magento-Configuration)
- [Transactional emails](Transactional-emails)
- [Recurring Email](Recurring-Email)
- [Recurring Email – Abandoned Cart](Recurring-Email-Abandoned-Cart)
- [Recurring Email – Wishlist Reminder](Recurring-Email-Wishlist-Remind)
  
### Other links:
- [Quick Start Guide](Quick-Start-Guide)
- [User Guide](User-Guide)
- [Contactsend Connect plug-in for Magento integration](Home)