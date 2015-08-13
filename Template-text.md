# Template text

The template text syntax is the same as that used for the standard Magento template. See the Magento documentation for more details. 

The following is an example of dynamic content:

    {{var obj.getAttribute()}}

## General attributes and objects

There are two specific objects in ContactLab **XML Delivery** templates - subscribers and products. These contain the attributes for each customer or subscriber and the associated product data. The following are examples of these two objects:

    {{var subscriber.getUnsubscriptionLink()}}

    {{var subscriber.getCustomerFirstname()}}

    [...]

    {{var subscriber.getCustomerDob()}}

The following attribute has been added by the Plugin to the subscriber objects:

    {{var subscriber.getProductsNumber()}}

This includes the number of products in the basket for the customer being processed.

The following is the syntax used to output the product template related to the nth product snippet:

    {{var products.getProduct1()}}

    {{var products.getProduct2()}}

    [...]

    {{var products.getProductX()}}

## Product snippets

The following are examples of how product attributes are output in product snippets. Attribute names depend on the Magento attribute set, as there may be user-defined attributes:

    {{var product.getSku()}}

    {{var product.getName()}}

    [...]

    {{var product.getQty()}}

***Next page:***  
[Preview](Preview)

----------

## Related Pages:

- [Managing Recurring emails](Managing Recurring emails)
- [Template information](Template information)
- [Product templates](Product templates)
- [Customer filter options](Customer filter options)
- [Cron information](Cron information)
- [Preview](Preview)
- [Debug extraction queries](Debug extraction queries)
- [Template types](Template Types)
- [Setup (plug in)](Setup (plug in))
- [Magento to ContactLab Configuration](Magento to ContactLab Configuration)
- [ContactLab to Magento Configuration](ContactLab to Magento Configuration)
- [Transactional emails](Transactional emails)
- [Recurring Email](Recurring Email)
- [Recurring Email – Abandoned Cart](Recurring Email – Abandoned Cart)
- [Recurring Email – Wishlist Reminder](Recurring Email – Wishlist Remind)
  
### Other links:
- [Quick Start Guide](Quick Start Guide)
- [User Guide](User Guide)
- [ContactLab Connect Plug-in for Magento Integration](Home)