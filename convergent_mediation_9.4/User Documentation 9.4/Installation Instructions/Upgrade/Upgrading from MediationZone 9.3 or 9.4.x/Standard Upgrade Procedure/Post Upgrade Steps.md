After completing the upgrade, there are several important steps to ensure a smooth transition and proper system functionality:

1.  Restoring Custom JAR Files
    

post-restore-jar

During the upgrade, the contents of `$MZ_HOME/common/lib` are cleared and replaced with updated JAR files. If you had previously added custom JAR files to your MediationZone installation, you will need to manually re-add them to the directory after the upgrade.

2.  Reinstalling the Legacy Desktop (If Needed)
    

post-reinstall-desktop

If you intend to continue using the Legacy Desktop, a fresh installation is required. Refer to Installation and Configuration of Legacy Desktop.

3.  Reviewing Post-Upgrade Notes
    

post-review-notes

Check the _Post Upgrade_ section in the Release Notes for each upgraded version. This section may contain additional steps or important considerations specific to your upgrade path.

4.  Resume Workflow Execution
    

post-resume-wf

*   Restart all ECs
    
    \]\]>
*   Enable all Workflow Groups either through the Execution Manager in Desktop or by executing the following command:
    
    wfgroupenable \\\*\]\]>
*   Enable all Workflows either through the Execution Manager in Desktop or by executing the following command:
    
    wfenable \\\*\]\]>
*   Start the Workflow Group either through the Execution Manager in Desktop or by executing the following command, which will automatically start the workflows within it.
    
    wfgroupstart \\\*\]\]>
*   Or start the Workflows either through the Execution Manager in Desktop or by executing the following command:
    
    wfstart \\\*\]\]>