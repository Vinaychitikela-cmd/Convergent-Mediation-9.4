It is possible to view and modify any field of the UDRs in the ECS storage, and to view the associated error codes and configurable error cases as well, by clicking on the **UDR Type** and **ECS Code** columns bringing up UDR File Editor where field modifications can be done.

_UDR File Editor (top) and Error Codes Table (bottom)_

Any changes to a UDR that is made using the UDR File Editor is logged in the System Log as a user event and includes the user id, date and time of change as well as the ECS ID for the modified UDR.

_Bulk Editor allowing matching and assigning configuration_

The UDRs in ECS can also be edited in a bulk (i.e. editing multiple records at the same time), allowing the user to use one of the two following methods:

*   The Matcher Configuration of one or more fields to find the records that should be edited, and then the Assignment Configuration to set the values in one or more fields as shown in the figure above. This option will show the results on each record processed by the edit – the change or the indication of no change.
    
*   Manual APL script that is written into a pop-up window.