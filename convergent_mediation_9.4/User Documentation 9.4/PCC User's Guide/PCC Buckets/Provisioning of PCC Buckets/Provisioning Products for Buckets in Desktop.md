Rules can be provisioned in the **PCC Usage Management** screen in Desktop.

To open the **PCC Usage Management** screen, click on the **Manage** screen option in Desktop and then click on the **PCC Usage Management** button. 

_PCC Usage Management screen_

In the PCC Usage Management screen you can view, add, edit and remove populated definitions for:

*   Product Mappings
    
*   Subscriber Profile
    
*   Product
    
*   Period
    
*   Capacity
    
*   Notification
    
*   Enforcement
    

See Product Data Model for information about the different definitions and their respective fields.

**Hint!**

Whenever configurations are viewed, added, edited, copied, or deleted, this is being logged for the EC log with log level INFO.

The system is by default configured to only register log entries with log level WARNING and higher, so if you want the log entries from the PCC Web UI to be registered, change the log level to INFO instead. See System Properties for further information.

Creating Product Definitions
============================

The different definitions need to be configured in the following order:

1.  Periods
    
2.  Capacity
    
3.  Enforcement
    
4.  Notification
    
5.  Product
    
6.  Subscriber Profile
    
7.  Product Mappings
    

The reason for the order stated above is that some definitions are selectable in other definitions as follows:

*   In the _**Product**_ you can select among the _**Capacities**_, _**Period**_, _**Enforcement**_, and _**Notification**_ definitions.
    
*   In the _**Subscriber Profile**_ you can select among the _**Product**_ definitions.
    
*   In the _**Product Mapping**_ you select among the _**Products**_ definitions.
    

See Product Data Model and Periods Data Model Rules, for more information about these dependencies.

To create the different definitions:

1.  In the **PCC Usage Management** screen, click on the definition type you want to create definitions for.   
    A new screen will be displayed where you can see the definitions that have already been created for the selected type. 
    
2.  Click on the **New** button, fill in the mandatory information and click **Save**.  
    The definition will be saved and listed in the view, and will now be selectable when creating other definition types that depends on it. 
    
    _Create Product dialog_
    
    _Product Mapping screen showing Product Mapping definitions_
    
    _Subscriber Profiles screen showing the Subscriber Profile definitions_
    

Editing a Product Definition
============================

To edit the different definitions:

1.  In the **PCC Usage Management** screen, click on the definition type you want to definitions for.   
    A new screen will be displayed where you can see the existing definitions. 
    
2.  Select the check box for the definition you want to edit and click on **Details** in the **Actions** column.  
    A dialog opens up displaying the configuration for the definition.
    
3.  Make your changes and click on the **Save** button.  
    The definition will be saved and listed in the view, and will now be selectable when creating other definition types that depends on it. 
    

Copying Product Definitions
===========================

To copy definitions:

1.  In the **PCC Usage Management** screen, click on the definition type you want to copy definitions for.   
    A new screen will be displayed where you can see the existing definitions. 
    
2.  Select the check box(es) for the definition(s) you want to copy and click on the **Copy** button.  
    The selected definition(s) will be copied with new ID(s) and you can then edit the definition(s) as described above.
    

Deleting Product Definitions
============================

To delete definitions:

1.  In the **PCC Usage Management** screen, click on the definition type you want to delete definitions for.   
    A new screen will be displayed where you can see the existing definitions. 
    
2.  Select the check box(es) for the definition(s) you want to copy and click on the **Delete** button.  
    You will get a question if you are sure you want to delete the definition(s).
    
3.  Click **OK** if you are sure.  
    The selected definition(s) will be deleted.