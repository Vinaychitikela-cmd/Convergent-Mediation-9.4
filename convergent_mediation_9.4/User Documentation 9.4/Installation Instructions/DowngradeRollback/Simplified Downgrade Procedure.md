A system downgrade is a user controlled downgrade to an older version of MediationZone.               

This procedure can be used after a simplified upgrade.   
To revert to a previously installed version, execute the following procedure:

1.  Ensure that the environment variables are set correctly:
    

**Variable**

**Description**

_MZ\_HOME_

This environment variable specifies where the software is installed.

_JAVA\_HOME_

This environment variable specifies where the JDK is installed.

_PATH_

This environment variable specifies where the search path must contain the following directories:

`$JAVA_HOME/bin:$MZ_HOME/bin`

**Example - Extracting the Upgrade Software**

text

2.  Disable all workflow groups, either from the Execution Manager in Desktop, or by entering the following command:
    
    wfgroupdisable \\\*\]\]>

note

**Note!**

If you use the `wfgroupdisable` command, make sure that you enable all system tasks again when you are done.

**Note!**

If you use the `wfgroupdisable` command, make sure that you enable all system tasks again when you are done.

3.  Stop all workflows. 
    
4.  Shut down all connected Desktops.
    
5.  If you want to see which Desktops that are connected, you can use the following command:
    
    pico -view\]\]>

note

**Note!**

This command will also display other pico instances, such as ECs..

**Note!**

This command will also display other pico instances, such as ECs..

6.  Shut down the Platform and all ECs.
    
    ... \]\]>
7.  Remove MZ\_HOME.
    
8.  Restore the backup of MZ\_HOME.
    
    $MZ\_HOME\]\]>
9.  If you are downgrading a system not using Derby, restore the database backup.
    

note

**Note!**

If you are using SAP HANA as the Platform database, you will need to disable TLS/SSL on the SAP HANA database before you downgrade your Platform.

**Note!**

If you are using SAP HANA as the Platform database, you will need to disable TLS/SSL on the SAP HANA database before you downgrade your Platform.

Resume Workflow Execution
=========================

1.  Set the environment variables JAVA\_HOME and PATH according to the system requirements of the restored version.
    

note**Note!**

You must rollback to Java 8 before you downgrade to MediationZone 8.3 or earlier. **Note!**

You must rollback to Java 8 before you downgrade to MediationZone 8.3 or earlier. 

**Example - Setting Environment Variables**

text

2.  Start the Platform and all ECs.
    
    ...\]\]>
3.  Import the configurations that were exported in the old version prior to the upgrade.      
    
    systemimport /\]\]>
4.  Start the real-time workflows.
    
5.  Enable the Workflow Groups.
    
    wfgroupenable \\\*\]\]>