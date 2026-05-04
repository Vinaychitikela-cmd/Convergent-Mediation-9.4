This section contains information that is specific to the database type Sybase IQ.

note

**Note!**

The Sybase IQ database type requires jConnect v16.0\_SP03\_PL13 or later.

**Note!**

The Sybase IQ database type requires jConnect v16.0\_SP03\_PL13 or later.

Supported Functions
===================

The Sybase IQ database can be used with:

*   Database Table Related Functions (APL)
    

note

**Note!**

In the case of Sybase CHAINED mode is enabled user may encounter exception:  
`SQLException: com.sybase.jdbc4.jdbc.SybSQLException: SET CHAINED command not allowed within multi-statement transaction.`  
User may avoid this exception by prepend `SET CHAINED OFF` before every SQL, Functions or Stored Procedures.

**Note!**

In the case of Sybase CHAINED mode is enabled user may encounter exception:  
`SQLException: com.sybase.jdbc4.jdbc.SybSQLException: SET CHAINED command not allowed within multi-statement transaction.`  
User may avoid this exception by prepend `SET CHAINED OFF` before every SQL, Functions or Stored Procedures.

*   APL function sqlexec 
    
*   Database Collection/Forwarding Agents
    
*   Event Notifications
    
*   SQL Collection/Forwarding Agents
    
*   SQL Loader Agent
    
*   Task Workflows Agents (SQL)
    

Preparations
============

The Sybase JDBC driver that is included in the SDK has to be downloaded to the Platform in order to connect to a Sybase IQ database from MediationZone.

You must proceed as follows:

1.  Go to the SAP Software Solutions web page for information about the SDK and included drivers:  
    [https://www.sap.com/index.html](https://www.sap.com/index.html)[.](http://www.sybase.com/download)
    
2.  Place the downloaded jar file in the `$MZ_HOME/3pp directory`.
    
3.  Restart the Platform and ECs.
    

Close Pooled Connections
========================

  The APL function `closePooledConnections` enables you to close a pooled connection with the Sybase IQ server. This feature helps you eliminate invalid connections.

note**Note!**

This function only closes _inactive_ connections, regardless of how long the connections have been idle.  **Note!**

This function only closes _inactive_ connections, regardless of how long the connections have been idle.  text

Parameters:

**Returned Value**

**Description**

`dbProfile`

The name of the database where the table is stored, preceded by the folder name.

**Example - Using APL function closePooledConnections**

text 100 ) { closePooledConnections("sybase\_iq.mydb"); profileUsageCnt = 0; }\]\]>

Performance Tuning
==================

The default maximum number of connections on an Execution Context is five. You can tune this number by setting the Execution Context property `sybase.iq.pool.maxlimit` in the relevant <pico>`.conf` file.

**Example - Setting the maximum number of connections for Sybase IQ**

text/pico:/val:config.properties.sybase.iq.pool.maxlimit 20\]\]>

There are two properties available for handling timeout of socket connections and socket threads:

`sybase.jdbc.socketread.timeout` with default value 180000 (3 minutes in milliseconds)

`sybase.jdbc.socketconnect.timeout`  with default value 30000 (30 seconds in milliseconds)

To specify other timeout values, in milliseconds, set the Execution Context properties in the relevant <pico>`.conf` file.

**Example - Setting the timeout for a socket tied to a Sybase IQ connection**

text/pico:/val:config.properties.sybase.jdbc.socketread.timeout 600000  $ mzsh topo set topo://container:/pico:/val:config.properties.sybase.jdbc.socketconnect.timeout 20000 \]\]>note

**Note!**

When using the timeout property you must ensure that you set a limit that exceeds your longest running query, otherwise you might terminate a connection while it is executing a query.

**Note!**

When using the timeout property you must ensure that you set a limit that exceeds your longest running query, otherwise you might terminate a connection while it is executing a query.