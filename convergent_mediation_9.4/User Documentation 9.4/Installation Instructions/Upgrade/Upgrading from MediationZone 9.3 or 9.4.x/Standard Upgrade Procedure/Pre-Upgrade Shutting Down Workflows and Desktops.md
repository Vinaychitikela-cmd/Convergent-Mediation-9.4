Before upgrading the Platform, all workflow groups, workflows, and connected Desktops must be properly shut down, except:

*   Workflows running on standalone ECs
    

### **Shut Down Workflow Groups, Workflows, and Desktops**

prepare-shutdown-all

1.  Disable all Workflow Groups and Workflows
    
    *   Disable all workflow groups and workflows to prevent automatic startup by the scheduler.
        
    *   Use the Execution Manager in Desktop (see Execution Manager for details) to disable all workflow groups and workflows.
        
    *   Or run the following MZSH command:
        
    *   wfgroupdisable \\\* # Disable all the workflows mzsh mzadmin/ wfdisable example, disable all the workflows under a folder mzsh mzadmin/ wfdisable ZZ\_SVC1234.\*\]\]>
2.  Stop all Workflow Groups and Workflows
    
    *   Use the Execution Manager in Desktop (see Execution Manager for details) to stop workflow group and workflows.
        
    *   Or run the following MZSH command:
        
    *   wfgroupstop \# Stop all the workflows mzsh mzadmin/ wfstop example, stop all the workflows under a folder mzsh mzadmin/ wfstop ZZ\_SVC1234.\*\]\]>
3.  Shut down all connected Desktops
    
    *   Instruct all users to close their Desktops before proceeding with the upgrade.
        
    *   To check which Desktops are currently connected, run the following MZSH command:
        
    *   desktopadmin -l\]\]>
    *   To shutdown the Desktop, run the following MZSH command:
        
    *   desktopadmin -x 1 "Shutting down for Platform upgrade"\]\]>