The DataVeracity\_Maintenance system task removes outdated Data Veracity data, provided that the state is REPROCESSED or DELETE\_APPROVED

The number of days to keep data is set in the DataVeracity\_Maintenance configuration dialog. It is also possible to fully turn off the cleanup of Reprocessed, Delete\_Approved or all of the UDRs.

When the DataVeracity\_Maintenance System Task is executed, the following event will happen:

*   UDRs will be removed from the various Data Veracity tables according to the configurations in the Cleanup tab. See the Cleanup Tab in Data Veracity Maintenance System Task Configuration for further information.
    
*   If the number of days after which data should be removed has been configured to 0 (zero) days, data will be removed every time the DataVeracity\_Maintenance System Task is executed, with a minimum time interval of one hour.  
     
    

falsetruefalsetruetruetruetruefalse

The section has the following subsection: