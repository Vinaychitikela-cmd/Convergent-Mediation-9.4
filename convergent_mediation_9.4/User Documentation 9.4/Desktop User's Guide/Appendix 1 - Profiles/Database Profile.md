In a Database profile configuration, you can create database profiles for use in various agents, profiles, and APL functions. These include:

*   Audit Profile
    
*   [Callable Statements (APL)](https://infozone.atlassian.net/wiki/pages/createpage.action?spaceKey=MD92&title=Callable%20Statements&linkCreation=true&fromPageId=111839758)
    
*   [Database Bulk Functions (APL)](https://infozone.atlassian.net/wiki/pages/createpage.action?spaceKey=MD92&title=Database%20Bulk%20Functions&linkCreation=true&fromPageId=111839758)
    
*   [Database Table Functions (APL)](https://infozone.atlassian.net/wiki/pages/createpage.action?spaceKey=MD92&title=Database%20Table%20Functions&linkCreation=true&fromPageId=111839758)
    
*   [Database Agents](https://infozone.atlassian.net/wiki/pages/createpage.action?spaceKey=MD92&title=Database%20Agents&linkCreation=true&fromPageId=111839758)
    
*   Data Masking Profile
    
*   Event Notifications
    
*   [Prepared Statements (APL)](https://infozone.atlassian.net/wiki/pages/createpage.action?spaceKey=MD92&title=Prepared%20Statements&linkCreation=true&fromPageId=111839758)
    
*   [Data Veracity Profile](https://infozone.atlassian.net/wiki/pages/createpage.action?spaceKey=MD92&title=Data%20Veracity%20Profile&linkCreation=true&fromPageId=111839758)
    
*   [Shared Table Profile](https://infozone.atlassian.net/wiki/pages/createpage.action?spaceKey=MD92&title=Shared%20Table%20Profile&linkCreation=true&fromPageId=111839758)
    
*   [SQL Agents](https://infozone.atlassian.net/wiki/pages/createpage.action?spaceKey=MD92&title=SQL%20Agents&linkCreation=true&fromPageId=111839758)
    
*   [SQL Loader Agent](https://infozone.atlassian.net/wiki/pages/createpage.action?spaceKey=MD92&title=SQL%20Loader%20Agent&linkCreation=true&fromPageId=111839758)
    
*   [Task Workflows Agents (SQL)](https://infozone.atlassian.net/wiki/pages/createpage.action?spaceKey=MD92&title=Appendix%203%20-%20Task%20Workflow%20Agents&linkCreation=true&fromPageId=111839758)
    

What a profile can be used for depends on the selected database type. The supported usage for each database type is described in their respective pages.

The Database profile is loaded when you start a workflow that depends on it. Changes to the profile become effective when you restart the workflow.

Configuration
=============

To create a new Database profile, click the **New Configuration** button from the Configuration dialog available from Build View, and then select **Database Profile** from the list of configurations.

The profile contains the standard configuration buttons as described in Common Configuration Buttons and one additional button:

**Button**

**Description**

External References

Click on this button to Enable External References in an agent profile field. Refer to Enabling External References in an Agent Profile Field in External Reference Profile for further information.

The Database profile has two tabs; **General** and **Properties**.

The General Tab
===============

In the **General** tab, the two radio buttons **Default Connection Setup** and **Advanced Connection Setup** make it possible to display different connection options.

Default Connection Setup
------------------------

Select the **Default Connection Setup** radio button to use a preconfigured connection string.

_The Database profile configuration - General tab_

**Setting**

**Description**

Default Connection Setup

Select this option to configure a default connection.

Advanced Connection Setup

Select this option to configure the data source connection using a connection string. For further information, see the section below, Advanced Connection Setup.

Database Type

Select any of the available database types. You may need to perform some preparations before attempting to connect to the database for the first time. For information about required preparations, see the section below, Database Types.

Database Name

Enter a name that identifies the database instance. For example, when you configure the profile for an Oracle database, this field should contain the SID.

Database Host

Enter the hostname or IP address of the host on which the database is running. Type it exactly as when accessing it from any other application within the network.

Port Number

Enter the database network port.

Username

Enter the database user name.

Password

Enter the database password.

Enable TLS Truststore

Enable TLS/SSL for connection to an SAP HANA Database. This option will be enabled by default. This option applies only to SAP HANA and will only be visible when SAP HANA is selected as the **Database Type**. For information about advanced connection for SAP HANA with TLS/SSL enabled, see SAP HANA DB.

noted83b9f52-c611-4ce5-b752-32052332d939

**Note!**

If the TLS truststore is configured for SAP HANA default connection setup, the following SAP HANA JDBC connection string properties will be added as well:

*   encrypt=true
    
*   hostNameInCertificate=\*
    

For information about SAP HANA  connection string properties, you can refer to the SAP HANA documentation at the SAP Help Portal.

**Note!**

If the TLS truststore is configured for SAP HANA default connection setup, the following SAP HANA JDBC connection string properties will be added as well:

*   encrypt=true
    
*   hostNameInCertificate=\*
    

For information about SAP HANA  connection string properties, you can refer to the SAP HANA documentation at the SAP Help Portal.

TLS Truststore

Enter the path and filename to the TLS/SSL trust store file that contains the SAP HANA hosting server's certificate. This option applies only for SAP HANA and will only be visible when SAP HANA is selected as the **Database Type**. 

TLS Truststore Password

Enter the password for the TLS/SSL trust store file. This option applies only to SAP HANA and will only be visible when SAP HANA is selected as the **Database Type**. 

Try Connection

Click to try the connection to the database, using the configured values.

Advanced-Connection-Setup Advanced Connection Setup
---------------------------------------------------

The **Advanced Connection Setup** enables you to specify a customized connection string. It can be used for Oracle RAC and Snowflake connections, or when you need to add additional properties to a connection. For more information, see the relevant subsections.

_Database profile configuration - Advanced Connection Setup_ 

**Setting**

**Description**

Default Connection Setup

Select to configure a default connection. For further information, see the section above, Default Connection Setup.

Advanced Connection Setup

Select to configure the data source connection using a connection string.

Database Type

Select any of the available database types. You may need to perform some preparations before attempting to connect to the database for the first time, see the respective pages for each database type for information.

Connection String

Enter a connection string containing information about the database and the means of connecting to it.

Notification Service

This field is used when the selected Database Type is Oracle. For more information, see Oracle.

Username

Enter the database user name.

Password

Enter the database password.

Try Connection

Click to try the connection to the database, using the configured values.

The Properties Tab
==================

The **Properties** tab allows you to configure additional properties for certain database types.

_The Database profile configuration - Properties tab_

Currently, the following properties can be configured:

**Database Type**

**Properties**

CSV

All properties described on the page [http://csvjdbc.sourceforge.net/doc.html](http://csvjdbc.sourceforge.net/doc.html) in the section section "Driver Properties" can be used.

MySQL

`mysql.connectionpool.maxlimit`

Oracle

`oracle.pool.connectionwaittimeout`  
`oracle.pool.maxlimit`  
`oracle.net.encryption_client`  
`oracle.net.encryption_types_client`  
`oracle.net.crypto_checksum_client`  
`oracle.net.crypto_checksum_types_client`

note4b9af7e0-c65f-4d33-9ee6-d3f7c5308c68

**Note!**

If `oracle.pool.connectionwaittimeout` is set in the Database profile, it will override the effective Execution Context Properties\-level `connectionpool.wait.timeout.milliseconds` value.

**Note!**

If `oracle.pool.connectionwaittimeout` is set in the Database profile, it will override the effective [Execution Context Properties](/wiki/spaces/MD94/pages/352185839/Execution+Context+Properties#Database-Properties)\-level `connectionpool.wait.timeout.milliseconds` value.

PostgreSQL

`postgresql.connectionpool.maxlimit`

SAP HANA

`sapdb.connectionpool.maxlimit`

notec9c7b485-9b1a-4afb-b426-55eb0be45a58

**Note!**

If you have configured any of these properties using topo or the **Connection String** field when making an **Advanced Connection Setup**, the properties configured in the **Properties** tab will override these.

**Note!**

If you have configured any of these properties using topo or the **Connection String** field when making an **Advanced Connection Setup**, the properties configured in the **Properties** tab will override these.

notec7057b12-1001-4ef2-8350-f48b53db963f

**Note!**

The effective behavior of `oracle.pool.maxlimit`, `postgresql.connectionpool.maxlimit`, and `sapdb.connectionpool.maxlimit` depends on the `connectionpool.strict.pool.size` setting at the Execution Context Properties level.

If `connectionpool.strict.pool.size` is set to `false` (default), the limit acts as a soft target. The pool may create temporary connections during load spikes, allowing database session counts to exceed this value.

If `connectionpool.strict.pool.size` is set to `true`, the limit becomes a hard cap. The pool enforces this as the absolute maximum number of pooled connections, ensuring predictable database session counts.

**Note!**

The effective behavior of `oracle.pool.maxlimit`, `postgresql.connectionpool.maxlimit`, and `sapdb.connectionpool.maxlimit` depends on the `connectionpool.strict.pool.size` setting at the [Execution Context Properties](/wiki/spaces/MD94/pages/352185839/Execution+Context+Properties#Database-Properties) level.

If `connectionpool.strict.pool.size` is set to `false` (default), the limit acts as a soft target. The pool may create temporary connections during load spikes, allowing database session counts to exceed this value.

If `connectionpool.strict.pool.size` is set to `true`, the limit becomes a hard cap. The pool enforces this as the absolute maximum number of pooled connections, ensuring predictable database session counts.

Database Typesdatabasetypes9
============================

The following table provides information on the database versions supported.

**Database**

**Version**

Cassandra

3.11.3

CSV

\-

DB2

10

Derby

10

MS SQL Server

2014, 2016, 2017, 2019, 2022, 2025, Azure SQL Database, Azure SQL Data Warehouse/Parallel Data Warehouse

MySQL

8

Netezza

\-

Oracle

12cR2/19c

PostgreSQL

12/13/14/15/16

Redshift

\-

SAP Hana

2.0 (See SAP documentation for information on latest supported SPS versions)

Snowflake

\-

Sybase IQ

The version of Sybase IQ support through the use of the JCONN4 driver

Teradata

16.20

TimesTen

11.2

Vertica

8.1

This section includes the following subsections: