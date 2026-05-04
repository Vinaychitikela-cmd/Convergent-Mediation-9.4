upgrade-ec-header

This page explains how to upgrade the Execution Container using the Standard Upgrade Procedure. Before proceeding, ensure that you have reviewed all the "Pre-Upgrade" pages.

During the upgrade process, always use the default application user, mzadmin, along with the correct password when prompted.

notee9b5b2ee-0704-48e9-878d-eb4acb852d48

**Note!**

Ensure that the `install.type` value is set to `ec` only when upgrading the Execution Container.

These properties should be configured according to the platform container setup. For more information, see Execution Container Properties.

**Note!**

Ensure that the `install.type` value is set to `ec` only when upgrading the Execution Container.

These properties should be configured according to the platform container setup. For more information, see [Execution Container Properties](/wiki/spaces/MD94/pages/352136814/Execution+Container+Properties).

Upgrading the Execution Container
---------------------------------

To upgrade the Execution container:

1.  Go to the Release Content Directory.
    

upgrade-ec-release-dir

Access the directory created during the extraction of the delivered `*.tgz` file in the Upgrade Preparation step.

2.  Execute the Upgrade Command.
    

upgrade-ec-upgrade-cmd

Pre-upgrade validations are performed to verify the environment and configuration, ensuring a seamless upgrade experience.

The following is validated:

*   install.xml parameters
    
*   mzadmin password
    
*   check that new version is not older than installed version
    

To perform validation without starting the upgrade, run the following command:

Run the following command to initiate the upgrade process:

note906b9c37-fd3e-4a12-b03f-40f058dd53ed

**Note!**

If the upgrade validation fails, there is no need to perform a rollback or restore, as the upgrade process has not yet begun.

**Note!**

If the upgrade validation fails, there is no need to perform a rollback or restore, as the upgrade process has not yet begun.

If validation fails but you choose to proceed, you can run the following command:

**Caution!**

You can choose to skip validation, but be aware that this bypasses checks for potential issues in your environment and configuration. If there are undetected problems, the upgrade may fail or cause unexpected behavior. Proceed with caution and ensure you have backups before continuing.

3.  Monitor the upgrade progress.
    

upgrade-monitor

The `./setup.sh upgrade` command generates a setup log file in the `$MZ_HOME/log` directory. To monitor the upgrade progress in real-time, use the following command in a separate window:

4.  Rollback in case of failure.
    

If the upgrade is aborted and a rollback is necessary, refer to Rollback for Standard Upgrades.

Execution Container Post-Upgrade Steps
--------------------------------------

The following needs to be done post upgrade:

post-upgrade-restart-ec

Restart ECs by running the following command:

\]\]>