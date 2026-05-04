Before upgrading the Platform, all workflow groups, workflows, and connected Desktops must be properly shut down, except:

*   Workflows running on ECSAs if upgrading from MediationZone 8.3 or earlier.
    

To shut down workflow groups, workflows, and Desktops:

1.  Disable all workflow groups and workflows.  
    Disable all workflow groups and workflows to prevent automatic startup by the scheduler.
    
    *   Use the Execution Manager in Desktop (see Execution Manager for details) to disable all workflow groups and workflows.
        
    *   Or run the following MZSH commands.
        
    *   wfgroupdisable \\\* # Disable all the workflows mzsh mzadmin/ wfdisable \\\*\]\]>

*   You can verify workflow status with the following command:
    

wide1800notef1f96918-bbfc-403d-a016-3f92a8080183

**Note!**

If you want to disable a subset of your workflows and workflow groups, make lists using the commands below and loop through the lists with the commands above.

wfgrouplist -mode E # List all workflows and if they are ENABLED or DISABLED mzsh mzadmin/ wflist -long -activationMode \]\]>**Note!**

If you want to disable a subset of your workflows and workflow groups, make lists using the commands below and loop through the lists with the commands above.

\# List all ENABLED workflow groups
mzsh mzadmin/<password> wfgrouplist -mode E 

# List all workflows and if they are ENABLED or DISABLED
mzsh mzadmin/<password> wflist -long -activationMode 

2.  Stop all workflow groups and workflows.
    
    *   Use the Execution Manager in Desktop (see Execution Manager for details) to stop workflow group and workflows.
        
    *   Or run the following MZSH command:
        
        wfgroupstop /\* # Stop all the workflows mzsh mzadmin/ wfstop /\*\]\]>

note9722f0b9-a49e-436d-a2e4-0a8fe1b63de0

**Note!**

If you want to stop a subset of your workflows and workflow groups, use the lists produced in the step before.

**Note!**

If you want to stop a subset of your workflows and workflow groups, use the lists produced in the step before.

3.  Shut down all connected Desktops.
    
    *   Instruct all users to close their Desktops before proceeding with the upgrade.
        
    *   To check which Desktops are currently connected, run the following MZSH command:
        
    *   desktopadmin -l\]\]>
    *   To shutdown the Desktop, run the following MZSH command:
        
    *   desktopadmin -x 1 "Shutting down for Platform upgrade"\]\]>
4.  Inform Web Desktop users
    

*   There is no need to manually shut down Web Desktop, as the upgrade procedure will handle it automatically. Note that the Web Desktop is not available in the new version.
    
*   To view if there are web desktops running in case you want to inform the users, run the following MZSH command:
    

wide1800