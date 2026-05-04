In configurations where Inter Workflow agents use SQL storage backed by PostgreSQL, input files are persisted as rows in the Inter Workflow storage table. The actual file payload is stored as large objects/BLOBs in the database.

When an Inter Workflow collection agent removes processed records from the storage table, the associated large objects/BLOBs are not automatically deleted. Over time, this can lead to unnecessary growth of the database.

To handle this, MediationZone provides a system task called **Interwf LOCleaner**, which is responsible for cleaning up unused large objects without impacting normal Inter Workflow performance.

note7bfcf09d-c7dd-48b1-b8e3-92fdb2b432c7

**Note!**  
The **Interwf LOCleaner** system task can be used for both Postgres and SAP HANA.

**Note!**  
The **Interwf LOCleaner** system task can be used for both Postgres and SAP HANA.

System task - Interwf LOCleaner
-------------------------------

The Interwf LOCleaner task is a platform-level maintenance task that deletes PostgreSQL large objects no longer needed by Inter Workflow storage.

*   **Default schedule**: Once per day at midnight.
    
*   **Configurable schedule**: Administrators can adjust the schedule to match local maintenance windows and operational requirements.
    
*   **Performance advantage**: Cleanup is decoupled from normal Inter Workflow execution so that Inter Workflow collectors and other database operations are not blocked or slowed down by maintenance.
    

The Interwf LOCleaner is configured in the **System Tasks** view, similarly to other maintenance tasks.

To open the Interwf LOCleaner system task configuration:

1.  Click **Configuration** and expand the **System Task** folder. Click the Interwf LOCleaner task.
    
2.  In the SystemTask folder, click the Interwf LOCleaner task workflow to open a workflow containing the agent.
    
3.  Double-click the agent icon to open the configuration.
    

_Interwf LOCleaner task configuration_

### Interwf LOCleaner settings

**Setting**

**Description**

Batch Size

Specifies how many large object identifiers (OIDs) are fetched from the interwf\_lo\_registry table and deleted per cleanup batch when using the registry-based approach (Approach 2). This controls how much work Interwf\_LOCleaner performs in each pass.

Cleanup Postgresql

Enables large-object cleanup for Inter Workflow profiles that use Database Storage backed by PostgreSQL. When selected, Interwf\_LOCleaner will clean up large objects according to the chosen approach.

Cleanup Sap Hana

Enables BLOB cleanup for Inter Workflow profiles that use Database Storage backed by SAP HANA. When selected, Interwf\_LOCleaner will ask the database to do the garbage collection.

note1e9da3d1-a10e-4b90-9488-1fdf5a5eacc8

**Note!**  
If using the Interwf LOCleaner with SAP HANA, the only configuration required is to enable this checkbox and ensure that the user configured in the Inter Workflow DB profile has ALTER permission on the IWF tables.

**Note!**  
If using the Interwf LOCleaner with SAP HANA, the only configuration required is to enable this checkbox and ensure that the user configured in the Inter Workflow DB profile has ALTER permission on the IWF tables.

Cleanup Approaches
------------------

There are two supported approaches for large object cleanup. Both are driven by the Interwf\_LOCleaner system task, but differ in how the task identifies which large objects to delete. Here is a high-level overview of each option.

### Approach 1 - Using the PostgreSQL vacuumlo Utility

In this approach, Interwf\_LOCleaner delegates the cleanup of orphaned large objects to PostgreSQL’s built-in vacuumlo utility.

**Prerequisites**

*   The vacuumlo binary must be installed on the Platform host.
    
*   The database user configured in the Inter Workflow database profile must have permission to delete large objects in the database.
    

**Configuration**

1.  Locate the vacuumlo utility on your PostgreSQL installation.
    

**Example on Linux**

2.  Copy or make this binary available on the Platform server that runs the Interwf LOCleaner task.
    
3.  Set the following system property to the absolute path of the vacuumlo binary:
    

**Example:**

"\]\]>

Once configured, the Interwf LOCleaner system task will invoke vacuumlo as part of its run and rely on PostgreSQL to remove unused large objects.

* * *

### Approach 2 - Using a Large Object Registry Table (interwf\_lo\_registry)

In this approach, MediationZone explicitly tracks large object identifiers (OIDs) in the same schema where Interworkflow tables are stored and removes them in a controlled way.

**Registry table**

The table is named:

`interwf_lo_registry`

A recommended query is:

sqlwide1800

*   oid – PostgreSQL large object identifier (OID).
    
*   profile\_name – Name of the Inter Workflow profile that created the large object.
    
*   created\_at – Timestamp when the registry entry was created.
    

**Creation**

The interwf\_lo\_registry table is included in the SQL statements that are generated when you create an Inter Workflow profile using Database Storage. We recommend creating the table by running those generated SQL statements (or by using the sample statement above) before enabling registry-based cleanup.

The Interwf LOCleaner system task and Inter Workflow collectors assume that interwf\_lo\_registry already exists; they do not create the table automatically at runtime. The database user configured in the Inter Workflow profile, therefore, does not need CREATE TABLE privileges specifically for this table as long as it has been created in advance.

**How it works**

1.  When an Inter Workflow **collector** cleans up data in the Inter Workflow storage table, it records the corresponding LO OIDs and profile name into interwf\_lo\_registry.
    
2.  When the **Interwf\_LOCleaner** system task runs:
    
    *   It reads the entries in interwf\_lo\_registry.
        
    *   It deletes the corresponding PostgreSQL large objects.
        
    *   It removes the processed registry entries from interwf\_lo\_registry.
        

This ensures that only large objects that have already been logically deleted from Inter Workflow storage are physically removed from the database.

### When to use this approach

*   Use this approach if you do not have the option to use Approach 1.
    

Operational Recommendations
---------------------------

*   Run Interwf\_LOCleaner during low-traffic windows (for example, nightly or during maintenance windows) to reduce the risk of impact on database performance with normal workflow processing.
    
*   Monitor:
    
    *   Total database size.
        
    *   Size of the large object catalog.
        
    *   The growth of interwf\_lo\_registry (if using the registry approach).
        
*   Ensure that any backup, restore, and disaster-recovery procedures take into account the presence of large objects and the cleanup strategy in use.