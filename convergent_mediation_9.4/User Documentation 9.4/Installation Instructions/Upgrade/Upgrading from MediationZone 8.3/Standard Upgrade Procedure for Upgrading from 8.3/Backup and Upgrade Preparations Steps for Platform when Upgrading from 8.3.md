Before starting the upgrade, ensure to make the following preparations:

1.  Backup your MediationZone configurations:
    
    In Desktop, use System Export to export a ZIP file containing all configurations, or use the following command.
    
    systemexport /.zip\]\]>
2.  Shutdown the system.
    
    This will shut down the platform and all ECs.  
    If you have disconnected ECSAs, use this script instead (it will omit the disconnected ECSAs).
    
    output.txt while IFS= read -r line; do pico=$(echo "$line" | awk '{ print $4 }') container=$(echo "$line" | awk '{ print $2 }') status=$(echo "$line" | awk '{ print $8 }') if \[\[ "$status" == \*running\* \]\]; then mzsh system stop "topo://container:$container/pico:$pico" fi done < output.txt\]\]>
3.  Make a backup.
    
    This step is an additional safety measure to ensure that if both the upgrade and rollback fail, you can restore the system using the backup.
    
    *   Backup of the Database (MZDB):  
        Create a backup of your MZDB and save it in a designated backup directory.
        
    
    For detailed instructions on performing an online backup, see Backup and Disaster Recovery Procedures.
    
    *   Backup of MZ\_HOME (Essential for Rollback):  
        To create a backup of your MZ\_HOME, use the following command:
        
    
    mv mzhome\_backup.tgz \]\]>

note738baf75-cd91-4835-8d1c-ec680899e396

**Note!**  
As the system is saving all upgrade history, you might want to exclude the archives from old upgrades (8.0, 8.1, etc): $MZ\_HOME/upgrade\_history.

**Note!**  
As the system is saving all upgrade history, you might want to exclude the archives from old upgrades (8.0, 8.1, etc): $MZ\_HOME/upgrade\_history.

3.  Backup files of features that use files as back-end (Aggregation, Inter Workflow, Duplicate File Detection, Duplicate UDR Detection, Error Correction System).
    
    tar -zcvf .tgz
    
    mv .tgz \]\]>
    
4.  Ensure Java compatibility:
    
    *   If your MediationZone version is 8.3 or lower and uses Java 8, install either Oracle JDK 17 or OpenJDK 17 on the servers hosting the Platform Container and Execution Containers.
        
    *   To check the MediationZone version: Click the **Help** button and select **About**.
        
5.  Verify system requirements:
    
    *   Ensure that the operating system, databases, and other third party product(s) meet the System Requirements.
        
    *   If an upgrade is required for the OS, database, or other third party product(s), complete it before upgrading MediationZone.
        
    *   This must be done for all machines hosting the system.
        
6.  Set environment variables.
    

**Variable**

**Description**

MZ\_HOME

Specifies where the software is installed.

JAVA\_HOME

Specifies where the JDK is installed.

PATH

Must include `$JAVA_HOME/bin:$MZ_HOME/bin`.

**Example - Setting environment variables**

7.  Prepare the staging directory by:
    
    *   Creating a dedicated directory for unpacking this and future releases (referred to as the staging directory).
        
    *   Ensuring it is separate from the MZ\_HOME directory.
        
8.  Move and cxtract the installer byMove the installer `*.tgz` file from your release delivery into the staging directory.
    
    *   Navigate to the staging directory and unpack the file using:
        
    
    .tgz\]\]>
    *   After unpacking, a new directory is created within the staging directory, containing the software to be installed. In these instructions, this directory is referred to as the release content directory.
        
9.  Copy The MediationZone license file into the **release content directory**.
    
    \]\]>
10.  Prepare the Installation by navigating to the **release content directory** and prepare the `install.xml` file by running the following command:
     
     ./setup.sh prepare\]\]>
     
     The \*.mzp packages have now been extracted, and the `install.xml`has been extracted into the **release content directory**. The `install.xml` file will automatically be populated with information from your existing installation.
     
11.  Copy the ported DTK Extensions from Port and commit your DTK extensions (if applicable) and place your DTK extensions (if any) in the following directory:
     
     .mzp /release/packages\]\]>
12.  Update the following properties in install.xml:  
     prepare-install-xmltrue
     
13.  Remove the following obsolete JVM arguments:
     
     *   If the current installation includes obsolete JVM arguments that are no longer supported in Java 17, they should be removed, and the JVM arguments section should be updated with compatible options. Ensure the JVM arguments in Java 17 corresponds to the Java 8 JVM arguments. Check the [official Java documentation](https://docs.oracle.com/en/java/javase/17/docs/specs/man/java.html) for details.
         
     *   See the [Java 17 documentation](https://docs.oracle.com/en/java/javase/17/docs/specs/man/java.html#obsolete-java-options) for details on ‘_Obsolete_’ and ‘_Removed_’ Java options since Java 8.
         
     *   For JVM arguments configuration, see Managing Picos with Topo.
         
14.  If you have a High Availability setup, you are advised to deactivate the failover functionality in the HA cluster daemon. You must ensure that no HA activities can impede the upgrade procedure.