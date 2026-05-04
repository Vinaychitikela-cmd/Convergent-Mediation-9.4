Once the new Platform and Remote Execution Container have been installed, you can start the migration process:

1.  Reinstall Desktop
    

sim-post-install-desktop

*   If you intend to continue using the Legacy Desktop, a fresh installation is required. Refer to Installation and Configuration of Legacy Desktop.
    

2.  Restore Configurations
    

sim-post-restore-config

*   System Import the backup configs from desktop or run following command:
    

systemimport /.zip\]\]>

3.  Restore migrated parameters, see Restore Parameter.
    
4.  Enable Workflow Groups and Workflows
    

sim-post-enable-wf

*   Enable back all the Workflow Groups and Workflows.
    
    wfgroupenable \\\* # Enable all the workflows mzsh mzadmin/ wfenable \# example, enable all the workflows under a folder # mzsh mzadmin/ wfenable ZZ\_SVC1234.\*\]\]>

5.  Starts Workflows
    

sim-post-start-wf

*   Starts all the Workflow Groups and Workflows again.
    
*   wfgroupstart \\\* mzsh mzadmin/ wfstart \\\*\]\]>