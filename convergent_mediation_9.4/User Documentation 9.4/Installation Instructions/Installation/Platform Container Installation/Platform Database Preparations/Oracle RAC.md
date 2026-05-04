With Oracle Real Application Clusters (RAC) it is possible to use two (or more) database instances at the same time, when extracting data from the database.

The settings assume that an existing Oracle Instance is ready for MediationZone use.

1.  Install Oracle RAC, create a database with shared storage on the cluster nodes and listeners according to normal Oracle RAC procedures.
    
2.  Modify the `install.xml` file to include the SID of _one_ of the instances or Service Name of the RAC cluster and modify other obvious information (such as the location of the shared storage place of the database files and the Oracle installation).
    
3.  Modify and run MediationZone Oracle scripts.
    
    1.  Modify the `oracle_create_instance.sh` file.  
        The following passage in the `oracle_create_instance.sh` file should be commented out. It is, however, important to make sure that listeners are running correctly for RAC instances/services since modification of the script causes it to not check for the presence of running listeners.
        
        text /dev/null # # if \[ $? -ne 0 \] ; then # echo "The listener for $ORACLE\_SID is not running, abort!" 1>&2 # exit 1 # fi\]\]>
        
        Ensure that each listener and instance running get a row each in the init<instance>.ora files located in $ORACLE\_HOME/dbs for each of the nodes.
        
    2.  Modify `oracle_create.sql`.  
        The following passage should be commented out. This makes the script create tables and users in the RAC instances, rather than create a new database/instance.
        
        text
        
        When running the MediationZone \*.sql scripts, the original file `$ORACLE_HOME/dbs/init*.ora` (\* = instance name) is replaced with a new .ora file. The original file has to be restored, hence the file created by MediationZone should not be used. The easiest way to restore the init<instance>.ora file is to copy it from the second node, since they should be identical on both hosts. An example of an init<instance>.ora is shown next:
        
        text
        
        The three occurrences of create tablespace should also be changed. Remove the path after `DATAFILE` and remove `REUSE` before `AUTOEXTEND`, so it looks like this:
        
        text
    3.  Run `oracle_create_instance.sh`  
        If the script fails, you must manually drop all objects in the `mzadmin` and `mzowner` schemas before you run it again.   
        

**Oracle RAC for High Availability with Failover**
--------------------------------------------------

If you want to set up an Oracle RAC for High Availability (HA) using Failover, you should use an active / passive / passive pattern where:

*   1 active instance runs the service and handles traffic.
    
*   2 passive instances remain available to take over if there is a failure.
    

It works like this:

*   In Oracle RAC, a service is assigned to specific instances as preferred (active) or available (passive).
    
*   If the active instance, or its server, becomes unavailable, the service fails over to one of the passive instances.
    
*   Clients connect using TNS descriptors or JDBC URLs that reference the Oracle RAC service and not a specific instance.
    

### Recommended service layout (active/passive/passive)

To create the recommended service layout:

1.  Setup an Oracle RAC database with three nodes, using the unique database name MZPRD and the instance names MZPRD1, MZPRD2, MZPRD3.
    
2.  Create and start a dedicated service for MediationZone, for example MZSVC:
    

wide1800wide1800

Flags:

*   \-r = preferred instances (active).
    
*   \-a = available instances (passive/failover targets). 
    

**Example - srvctl Status Service Output**

Below, the active/passive/passive configuration is displayed in action:

If MZPRD1 fails, the Oracle Clusterware automatically relocates the service to MZPRD2 or MZPRD3.

### **Client Connectivity Patterns**

Best practice for client connectivity patterns is to use SCAN. 

If your cluster has a SCAN name (for example, mz-scan.mycorp.local) that resolves to three SCAN VIPs, the clients will discover the cluster automatically.

If you must list three nodes explicitly, use the node VIPs in the connect descriptor. Configure with LOAD\_BALANCE=OFF and FAILOVER=ON to align with active/passive/passive.

Below follows examples for two different options using three nodes and tnsnames.ora (OCI/SQL\*Plus/ODP.NET).

**Example - Option A: SCAN (recommended)**

**Example - Option B: Three explicit hosts**

 Below follows examples for two different options using JDBC Thin URS (for Java clients).

**Example - Option A: SCAN**

 **Example - Option B: Three explicit hosts**