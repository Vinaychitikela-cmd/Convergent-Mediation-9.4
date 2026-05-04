This section contains information that is specific to the database type SAP HANA.

note

**Note!**

The default MediationZone installation with configured clean up tasks in “SystemTasks” shall work fine with an SAP HANA DB instance of 64GB.

If additional MediationZone processing services are configured to use the same SAP HANA DB instance, it is likely that additional resources will be needed to accommodate to the increased load.

The services mentioned are Aggregation, Inter-workflow, Duplicate UDR checking and Data Veracity that use the SAP HANA DB storage.

**Note!**

The default MediationZone installation with configured clean up tasks in “SystemTasks” shall work fine with an SAP HANA DB instance of 64GB.

If additional MediationZone processing services are configured to use the same SAP HANA DB instance, it is likely that additional resources will be needed to accommodate to the increased load.

The services mentioned are Aggregation, Inter-workflow, Duplicate UDR checking and Data Veracity that use the SAP HANA DB storage.

**Warning**!

It is possible that errors and misconfigurations in workflow can occur during the design and implementation. This can lead to inefficient use of resources such as a spike in memory consumption.

Addressing these errors before deployment to production is crucial to ensure optimal usage of SAP HANA DB resources.

 Supported Functions
====================

 The SAP HANA database can be used with the following functionality:

*   Callable Statements (APL) 
    
*   Database Bulk Lookup Functions (APL)
    
*   Database Table Related Functions (APL)
    
*   Database Agents
    
*   Data Masking Profile
    
*   Event Notifications
    
*   Prepared Statements (APL)
    
*   Shared Table Profile
    
*   SQL Collection/Forwarding Agents
    
*   SQL Loader Agent
    
*   Task Workflows Agents (SQL)
    

In addition to the functions listed above, the SAP HANA database can be used with the following functionality:

*   Audit Profile
    

note

**Note!**

The SAP HANA database availability is dependent on the scenario and customer landscape. Therefore, any solution designed using the jdbc connection to SAP HANA for real-time applications must be made to handle the same availability as achieved by the implementation of the underlying SAP HANA instance.

**Note!**

The SAP HANA database availability is dependent on the scenario and customer landscape. Therefore, any solution designed using the jdbc connection to SAP HANA for real-time applications must be made to handle the same availability as achieved by the implementation of the underlying SAP HANA instance.

Properties
==========

When selecting the SAP HANA database type, you can configure the following property using the **Properties** tab in the Database profile:

`sapdb.connectionpool.maxlimit`

Preparations
============

A driver, provided by your SAP contact, is required to connect an SAP HANA database. This driver must be stored on the Platform Container host and each Execution Container host that will connect to a SAP HANA database.

To access the SAP HANA database, follow the steps below:

1.  Copy the driver to the directory `MZ_HOME/3pp` in the Platform or EC Container.
    
2.  Restart the Platform and ECs for the change to take effect.
    

Advanced Connection Configuration for SAP HANA with TLS/SSL
===========================================================

When connecting to an SAP HANA database with TLS/SSL enabled, the connection string will require additional properties for the connection.

_SAP HANA Advanced Connection Setup with a JDBC connection string to a SAP HANA database with TLS/SSL enabled._

For list of JDBC connection string properties required to connect your TLS/SSL enabled SAP HANA hosting server, you can refer to the SAP HANA documentation at the SAP Help Portal.