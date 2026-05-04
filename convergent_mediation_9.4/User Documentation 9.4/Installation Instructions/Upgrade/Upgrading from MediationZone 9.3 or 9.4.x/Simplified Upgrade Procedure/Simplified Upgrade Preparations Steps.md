The preparation steps do not impact the running system and can be completed in advance.

Before starting the upgrade, ensure the following preparations are made:

1.  Make a backup
    

sim-prepare-backup

This step is an additional safety measure to ensure that if both the upgrade and rollback fail, you can restore the system using the backup.

*   Backup of the Database (MZDB):  
    Create a backup of your MZDB and save it in a designated backup directory.
    

For detailed instructions on performing an online backup, refer to Backup and Disaster Recovery Procedures.

*   Backup of MZ\_HOME (Essential for Rollback):  
    To create a backup of your MZ\_HOME, use the following command:
    

mv mzhome\_backup.tgz \]\]>

*   Backup of MediationZone configurations:
    

In Desktop, navigate to System Export and export a ZIP file containing all configurations, or use the following command.

systemexport /.zip\]\]>

2.  Verify system requirements
    

sim-prepare-system-req

*   Ensure that the operating system and database meet the System Requirements.
    
*   If an upgrade is required for the OS or database, complete it before upgrading MediationZone.
    
*   This must be done for all machines hosting the system.
    

3.  Set environment variables
    

sim-prepare-env

**Variable**

**Description**

MZ\_HOME

Specifies where the software is installed.

JAVA\_HOME

Specifies where the JDK is installed.

PATH

Must include `$JAVA_HOME/bin:$MZ_HOME/bin`.

**Example - Setting Environment Variables**

4.  Prepare parameter migration, see Parameter Migration Preparation .