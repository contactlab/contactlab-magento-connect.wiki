# System requirements

To be able to use the Contactsend Connect plug-in for Magento integration, your system needs to meet the following requirements:

-   Magento:  
  - Community Edition: 1.4 and later
  - Enterprise Edition: 1.1 and later  

**Note:**  
While we take all reasonable steps to ensure the functionality of the plug-in, it may not have been tested against every Magento release.

-   PHP Compatibility:
    -   5.2.13 - 5.3.24  
-   Required extensions:
    -   PDO\_MySQL
    -   simplexml
    -   mcrypt
    -   hash
    -   GD
    -   DOM
    -   iconv
    -   curl
    -   SOAP (if the Webservices API is to be used)
    -   Safe_mode set to off
    -   Memory_limit should be no less than 256MB (512MB is preferred)
-   MySQL:
    -   EE 1.13.0.0 or later: MySQL 5.0.2 or later
    -   EE 1.12.0.2 or earlier: MySQL 4.1.20 or later
    -   CE (all versions): MySQL 4.1.20 or later
-   Server hosting set-up:
    -   Ability to run scheduled jobs (crontab) with PHP 5
    -   Ability to override options in **.htaccess** files
  
**Note:**  
Contactsend Connect for Magento is intended for use with a standard Magento installation. If you use other plug-ins with the same installation, there may be compatibility issues that require system integration updates.  
  
***Next page:***  
[Before you start](Before-you-start)

----------

## Related Pages:

- [Before you start](Before-you-start)
- [Installation](Installation)
  
### Other links:
- [Quick Start Guide](Quick-Start-Guide)
- [User Guide](User-Guide)
- [Contactsend Connect plug-in for Magento integration](Home)