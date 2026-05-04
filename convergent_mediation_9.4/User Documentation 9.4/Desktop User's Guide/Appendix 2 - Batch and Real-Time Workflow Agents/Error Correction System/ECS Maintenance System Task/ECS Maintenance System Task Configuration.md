To open the ECS Maintenance system task configuration:

1.  Click **Build** and expand the **System Task** folder. Click the ECS\_Maintenance task.
    
2.  In the SystemTask folder, click the ECS\_Maintenance workflow to open a workflow containing the ECS Maintenance agent.
    
3.  Double-click the agent icon to open the configuration.
    

Cleanup Tab
-----------

[](/wiki/download/attachments/23205213/ecs_cleaner.png?version=1&modificationDate=1686822604237&cacheVersion=1&api=v2)

**Setting**

**Description**

UDRs

Select this checkbox to delete UDRs from the ECS when they are older than the number of days stated (maximum 999 days). The default setting is 7 days. Clear this checkbox to keep the UDRs until manually cleaned out via the ECS Inspector. 

Enter 0 (zero) to remove all UDRs in state **Reprocessed** whenever the cleanup task is run, with a minimum time interval of one hour. 

Batches

Select this checkbox to delete batches from the ECS when they are older than the number of days stated (maximum 999 days). The default setting is 7 days. Clear this checkbox to keep the batches until manually cleaned out via the ECS Inspector. 

Enter 0 (zero) to remove all batches in state **Reprocessed** whenever the cleanup task is run, with a minimum time interval of one hour.

Statistics

Select this checkbox to delete statistical data from the ECS when it is older than the number of days stated (1 - 999 days). The default setting is 21 days. Clear this checkbox to keep the statistics in the system. There is no other way to remove the ECS statistics via the GUI.

Report Tab
----------

**Setting**

**Description**

UDR Statistics

Select this checkbox to create UDR Statistics report data.

Batch Statistics

Select this checkbox to create Batch Statistics report data.

Email

Enter an email address to the receiver of the report. For information about email addresses, see Access Controller.