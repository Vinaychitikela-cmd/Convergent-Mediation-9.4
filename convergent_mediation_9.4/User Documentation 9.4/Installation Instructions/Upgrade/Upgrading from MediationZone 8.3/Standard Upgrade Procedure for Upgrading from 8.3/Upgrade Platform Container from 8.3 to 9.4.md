During the upgrade process, always use the default application user, mzadmin, along with the correct password when prompted.

Upgrading the Platform Container
--------------------------------

To upgrade the platform container:

1.  Go to the Release Content Directory which is the directory created during the extraction of the delivered `*.tgz`file in the Upgrade Preparation step.
    
2.  Execute the Upgrade Command to initiate the upgrade process. Pre-upgrade validations will be performed to verify the environment and configuration, ensuring a seamless upgrade experience.
    
    If the upgrade validation fails, there is no need to perform a rollback or restore, as the upgrade process has not yet begun.
    

note58db9b65-bbd1-45a3-a8de-f49378d21dae

**Note!**

If validation fails but you choose to proceed, you can run the following command:

**Note!**

If validation fails but you choose to proceed, you can run the following command:

./setup.sh upgrade -skip-validate 

**Caution!**

You can choose to skip validation, but be aware that this bypasses checks for potential issues in your environment and configuration. If there are undetected problems, the upgrade may fail or cause unexpected behavior. Proceed with caution and ensure you have backups before continuing.

To perform validation without starting the upgrade, run the following command:

wide1800

3.  Monitor the upgrade progress.  
    The `./setup.sh upgrade` command generates a setup log file in the `$MZ_HOME/log` directory. To monitor the upgrade progress in real-time, use the following command in a separate window:
    
4.  Rollback in case of failure.  
    If the upgrade is aborted and a rollback is necessary, use the backups created during the Backup and Upgrade Preparations Steps for Platform when Upgrading from 8.3.
    
    1.  Delete the contents in $MZ\_HOME and copy the backup mzhome back to the $MZ\_HOME.
        
    2.  Restore MZDB in database with the backup.
        
    3.  Kill all processes and restart platform/ec.
        

noteaeba5fd2-5b04-4339-b42f-d6b968960997

**Note!**

If any configurations become invalid during the upgrade, these will be listed in the log file. There is no cause for concern, as configuration errors will be solved when importing the upgraded configuration done as part of the preparation for upgrade procedures.

**Example - Output in the upgrade\_<timestamp>.log file with invalid configurations.**

text

**Note!**

If any configurations become invalid during the upgrade, these will be listed in the log file. There is no cause for concern, as configuration errors will be solved when importing the upgraded configuration done as part of the preparation for upgrade procedures.

**Example - Output in the upgrade\_<timestamp>.log file with invalid configurations.**

Mon Nov 19 10:52:10 CET 2013 Regenerating configs 
The following configurations changed status 
and may require manual attention: 
Workflow Test.WF1 became invalid, 
Workflow Test.WF2 became invalid, 
APL Code Test.apl\_profile became invalid,

Platform Container Post-Upgrade Steps
-------------------------------------

The following post-upgrade steps need to be performed:

1.  Start the Platform if it is not running  
    Run the first command to verify the Platform is running. Start it if necessary:
    
2.  Start Desktop by running the following commands:
    
    Desktop is accessible in a browser at:
    
    :9001/desktop/\]\]>

**Hint!**

Default port: **9001**. If this was changed during the upgrade—`install.xml`parameter `ui.webserver.port`—use the updated value.

If you need to modify the UI port, execute this command and restart the ui process:

/pico:ui/val:config.properties.ui.webserver.port \]\]>notef0658c28-a712-49f9-b66e-399180aacbeb

**Note!**

The Legacy Desktop is also available, but will be phased out in future major release. Download and install the Desktop launcher: Installing the Desktop Launcher. Ensure you run Java 17 locally.

**Note!**

The Legacy Desktop is also available, but will be phased out in future major release. Download and install the Desktop launcher: [Installing the Desktop Launcher](/wiki/spaces/MD94/pages/352147511/Installing+the+Desktop+Launcher). Ensure you run Java 17 locally.

3.  Import the Upgraded Configuration from step [https://infozone.atlassian.net/wiki/x/GgF-I](https://infozone.atlassian.net/wiki/x/GgF-I).  
    You can import the upgraded configuration either via the UI or using the following command:
    
    / systemimport .zip\]\]>
4.  Regenerate configurations.  
    Run the following command to regenerate configurations: