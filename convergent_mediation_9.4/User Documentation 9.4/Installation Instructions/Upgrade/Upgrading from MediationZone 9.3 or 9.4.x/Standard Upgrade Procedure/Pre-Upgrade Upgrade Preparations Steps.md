The preparation steps do not impact the running system and can be completed in advance.

Before Starting the Upgrade, Ensure the Following Preparations Are Made:

1.  Create a Backup
    

prepare-backup

This step is an additional safety measure to ensure that if both the upgrade and rollback fail, you can restore the system using the backup.

*   Backup of the Database (MZDB):  
    Create a backup of your MZDB and save it in a designated backup directory.
    

For detailed instructions on performing an online backup, see toBackup and Disaster Recovery Procedures.

*   Backup of MZ\_HOME (Essential for Rollback):  
    To create a backup of your MZ\_HOME, use the following command:
    

mv mzhome\_backup.tgz \]\]>

*   Backup of MediationZone configurations:
    

In desktop, navigate to System Export and export a ZIP file containing all configurations, or use following command.

systemexport /.zip\]\]>

2.  Verify System Requirements
    

prepare-system-req

*   Ensure that the **operating system** and **database** meet the System Requirements.
    
*   If an upgrade is required for the **OS** or **database**, complete it before upgrading MediationZone.
    
*   This must be done for all machines hosting the system.
    

3.  Set Environment Variables
    

prepare-env

**Variable**

**Description**

MZ\_HOME

Specifies where the software is installed.

JAVA\_HOME

Specifies where the JDK is installed.

PATH

Must include `$JAVA_HOME/bin:$MZ_HOME/bin`.

**Example - Setting environment variables**

4.  Prepare the Staging Directory
    

prepare-staging

*   Create a dedicated directory for unpacking this and future releases (referred to as the staging directory).
    
*   Ensure it is separate from the MZ\_HOME directory.
    

5.  Move and Extract the Installer
    

prepare-installer

*   Move the installer `*.tgz` file from your release delivery into the **staging directory**.
    
*   Navigate to the **staging directory** and unpack the file using:
    

.tgz\]\]>

*   After unpacking, a new directory is created within the **staging directory**, containing the software to be installed. In these instructions, this directory is referred to as the **release content directory**.
    

6.  Copy The MediationZone License
    

prepare-license

*   Copy the MZ license file into the **release content directory**.
    

\]\]>

7.  Prepare the Installation
    

prepare-installation

*   Navigate to the **release content directory** and prepare the `install.xml` file by running the following command:
    

./setup.sh prepare\]\]>

*   The \*.mzp packages have now been extracted, and the `install.xml` has been extracted into the **release content directory**. The `install.xml` file will automatically be populated with information from your existing installation.
    

8.  Copy DTK Extensions (If Applicable)
    

prepare-dtk

*   Place your DTK extensions (if any) in the following directory:
    

.mzp /release/packages\]\]>

9.  Update Properties in install.xml
    

prepare-install-xml

**Property**

**Description**

_install.admin.password_

This property must be set with your current administrator password.

_**If you are using Oracle as platform database**_

_install.ora.owner_

This property must be set with the current Oracle database owner's username.

_install.ora.password_

This property must be set with the current password of your Oracle database owner.

_**If you are using PostgreSQL as platform database**_

_install.pg.owner_

This property must be set with the current Postgres database owner's username.

_install.pg.password_

This property must be set with the current password of your Postgres database owner.

10.  Remove Obsolete JVM Arguments
     

prepare-jvm-arg

*   If the current installation includes obsolete JVM arguments that are no longer supported in Java 17, they should be removed, and the JVM arguments section should be updated with compatible options.
    
*   Refer to the [https://docs.oracle.com/en/java/javase/17/docs/specs/man/java.html#obsolete-java-options](https://docs.oracle.com/en/java/javase/17/docs/specs/man/java.html#obsolete-java-options) for details on ‘_Obsolete_’ and ‘_Removed_’ Java options since Java 8.
    
*   For JVM arguments configuration, see Managing Picos with Topo.
    

11.  Web Services Workflow Packages
     

prepare-web-sevices

*   If your system contains workflow packages with workflows using Web Services, follow the steps outlined in Workflow Packages Containing Web Services before proceeding with the upgrade.
    

12.  PCC Extensions
     

prepare-pcc

*   PCC Extensions (the `*.mzp` file(s) containing your custom data model(s)) must be recompiled according to the instructions provided on this page.
    

13.  High Availability
     

prepare-HA

*   If you have a High Availability setup, you are advised to deactivate the failover functionality in the HA cluster daemon. You must ensure that no HA activities can impede the upgrade procedure.