upgrade-platform-header

This page explains how to upgrade the Platform using the Standard Upgrade Procedure. Before proceeding, ensure that you have reviewed all the "Pre-Upgrade" pages.

During the upgrade process, always use the default application user, mzadmin, along with the correct password when prompted.

Upgrading the Platform Container
--------------------------------

To upgrade the Platform container:

1.  Go to the Release Content Directory
    

nav-release-content

Access the directory created during the extraction of the delivered `*.tgz` file in the Upgrade Preparation step.

2.  Execute the Upgrade Command
    

upgrade-exec

Pre-upgrade validations are performed to verify the environment and configuration, ensuring a seamless upgrade experience.  
The following is validated:

*   install.xml parameters
    
*   mzadmin password
    
*   db owner password
    
*   db parameters
    
*   checks that tables exist in the db
    
*   Check that new version is not older than installed version
    

To perform validation without starting the upgrade, run the following command:

Run the following command to initiate the upgrade process.

note0bfaff78-0f4f-417a-bffa-64887bb90698

**Note!**

If the upgrade validation fails, there is no need to perform a rollback or restore, as the upgrade process has not yet begun.

**Note!**

If the upgrade validation fails, there is no need to perform a rollback or restore, as the upgrade process has not yet begun.

If validation fails but you choose to proceed, you can run the following command.

**Caution!**

You can choose to skip validation, but be aware that this bypasses checks for potential issues in your environment and configuration. If there are undetected problems, the upgrade may fail or cause unexpected behavior. Proceed with caution and ensure you have backups before continuing.

3.  Monitor the Upgrade Progress
    

upgrade-monitor

The `./setup.sh upgrade` command generates a setup log file in the `$MZ_HOME/log` directory. To monitor the upgrade progress in real-time, use the following command in a separate window:

4.  Rollback in Case of Failure  
    If the upgrade is aborted and a rollback is necessary, refer to Rollback for Standard Upgrades.
    

notea2daef27-5b65-4f74-89b8-ae2f6dd68b5f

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

1.  Start the Platform
    

upgrade-start-platform

Run the following command to start the platform:

2.  Start the Desktop
    

upgrade-start-vaadin

Run the command below to start the Desktop:

The Desktop is accessible in a browser at:

:9001/desktop/\]\]>

(Default port: **9001**. If this was changed during the upgrade—`install.xml` parameter `ui.webserver.port`—use the updated value.)

notee02acc6d-8587-41de-aabc-41648b306b4c

**Note!**

You can still use the Legacy Desktop.

**Note!**

You can still use the Legacy Desktop.

3.  Change the UI Port (Optional)
    

upgrade-change-port

If you need to modify the UI port, execute:

/pico:ui/val:config.properties.ui.webserver.port \]\]>

4.  Import the Upgraded Configuration
    

upgrade-import-config

You can import the upgraded configuration either via the UI or using the following command:

/ systemimport .zip\]\]>

(See Restore your version 8.x configuration for details.)

5.  Regenerate Configurations
    

upgrade-regen

Run the following command to regenerate configurations: