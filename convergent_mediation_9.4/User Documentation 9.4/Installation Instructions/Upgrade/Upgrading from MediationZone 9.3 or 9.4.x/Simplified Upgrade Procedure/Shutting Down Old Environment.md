Before migrating to the new Mediationzone, ensure that all workflow groups, workflows, connected Desktops, ECs, and the Platform are properly shut down. Then, remove the `$MZ_HOME` directory to allow the new MediationZone installation in the same location.

Shut Down Workflow Groups, Workflows, and Desktops
==================================================

sim-shut-wf

To shut down workflow groups, workflows and Desktops:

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

Shutdown Platform and ECs
=========================

To shutdown Platform and ECs:

sim-shut-ec

1.  Shutdown ECs by running the following command:
    

*   \]\]>

2.  Shutdown Platform by running the following command:
    

Empty $MZ\_HOME Directory
=========================

sim-empty-mzhome

For each container, remove the content in $MZ\_HOME by running the following command:

/MZ\_HOME\_\]\]>