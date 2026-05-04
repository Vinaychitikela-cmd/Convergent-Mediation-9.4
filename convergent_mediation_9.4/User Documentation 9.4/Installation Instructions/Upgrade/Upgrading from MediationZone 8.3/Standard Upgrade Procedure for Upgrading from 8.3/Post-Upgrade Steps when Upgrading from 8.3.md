After completing the upgrade, there are several important steps to ensure a smooth transition and proper system functionality:

1.  Restore custom JAR files.  
    post-restore-jartrue
    
2.  Reinstall the Legacy Desktop (if needed).  
    post-reinstall-desktoptrue
    
3.  Review post-upgrade notes.  
    post-review-notestrue
    
4.  Restoring parameter values.  
    If you modified any parameters as part of the pre-upgrade process Increasing Memory And Timeout Settings when Upgrading from 8.3, reset them to their original values to ensure system stability and proper configuration.
    
5.  Resume workflow execution.  
    After the upgrade process, ECSAs from MediationZone Version 8.3 will be automatically converted to ECs. The workflows in these ECs will have the same characteristics as ECSAs.  
    If you do not want to enable and start all workflow groups and workflows, you can reuse your lists with the subset that was disabled and stopped from Shutting Down Workflows and Desktops when Upgrading from 8.3 to 9.4 .
    
    1.  Restart all ECs.  
        If you have disconnected 8.3 ECSAs, these need to be stopped before you start up your new ECs. Each of the ECSAs will have a file in the log directory where the java process id can be found and used when shutting down.
        
        .pid kill \]\]>
    2.  Restart ECs command:
        
        \]\]>
    3.  Enable all Workflow Groups either through the Execution Manager in Desktop or by executing the following command:
        
        wfgroupenable \\\*\]\]>
    4.  Enable all Workflows either through the Execution Manager in Desktop or by executing the following command:
        
        wfenable \\\*\]\]>
    5.  Start the Workflow Group either through the Execution Manager in Desktop or by executing the following command, which will automatically start the workflows within it.
        
        wfgroupstart \\\*\]\]>
    6.  Or start the Workflows either through the Execution Manager in Desktop or by executing the following command:
        
        wfstart \\\*\]\]>
6.  Cleanup of $MZ\_HOME (optional step).  
    If the upgrade is successful, you may want to remove obsolete data in your $MZ\_HOME to save disk space.
    

**/data**

Derby database files (if any).

**/upgrade\_history**

Historic upgrade data.