To open the Data Veracity Maintenance system task configuration:

1.  Go to the **Configuration** screen and select SystemTask folder from the Configurations Navigator.  
    
    _DataVeracity\_Maintenance workflow in SystemTask_
    
2.  Click the **DataVeracity\_Maintenance** workflow.
    
3.  In the workflow, double-click the agent icon or select the agent icon and click the  **Edit** button to open the agent configuration dialog.
    

note

**Note!**

Any UDRs that has the state Pre\_Delete will have to be approved for deletion by a user with the appropriate privileges and permissions. Pre\_Delete UDRs will not be removed by the DataVeracity\_Maintenance System Task workflow.

**Note!**

Any UDRs that has the state Pre\_Delete will have to be approved for deletion by a user with the appropriate privileges and permissions. Pre\_Delete UDRs will not be removed by the DataVeracity\_Maintenance System Task workflow.

Cleanup Tab
===========

_DataVeracity\_Maintenance configuration_  

**Setting**

**Description**

Reprocessed

If this check box is selected, UDRs with the state Reprocessed will be deleted from all Data Veracity tables when they are older than the number of days stated (maximum 999 days). If disabled, the UDRs will remain until manually cleaned out via the Search option in the Data Veracity Web UI . If 0 (zero) is entered, all UDRs with state Reprocessed will be removed whenever the cleanup task is performed, with a minimum time interval of one hour.

Default setting is 7 days.

Delete\_Approved

If this check box is selected, UDRs with the state Delete\_Approved will be deleted from all Data Veracity tables when they are older than the number of days stated (maximum 999 days). If disabled, the UDRs will remain until manually cleaned out via the Search option in the Data Veracity Web UI . If 0 (zero) is entered, all UDRs with state Delete\_Approved will be removed whenever the cleanup task is performed, with a minimum time interval of one hour.

Default setting is 7 days.