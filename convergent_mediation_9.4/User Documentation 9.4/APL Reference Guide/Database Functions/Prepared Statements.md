A prepared statement is used to execute a statement multiple times efficiently. The Prepared Statement related functions support database failover, which is useful in a replicated database environment, by receiving multiple database profiles.

If a workflow failure occurs using one database profile, a failover process starts to replace that profile with the next available one. If none of the supplied profiles could be used, a null value will be returned.

note

**Note!**

Failovers can be triggered by all errors that occur while connecting to the database or executing commands, not exclusively due to connection problems.

Please refer to the Notes section on the Database Functions page for details on the allowed database data types.

**Note!**

Failovers can be triggered by all errors that occur while connecting to the database or executing commands, not exclusively due to connection problems.

Please refer to the Notes section on the [Database Functions](/wiki/spaces/MD94/pages/352150245/Database+Functions) page for details on the allowed database data types.

The following functions for Database Prepared Statements are described here:

22falsedefaultlisttrue

sqlPrepSelect
-------------

The `sqlPrepSelect` function is used when selecting data from database tables.

**Parameter**

**Description**

`sqlStatement`

SQL string containing one or more parameter placeholders ('?').

`parameter(s)`

Value(s) to bind against parameter placeholders.

`DBProfile/s)`

Name of the database profile(s) to use for access.

`disableCommit` (Removed since MediationZone 9.3.0.1)

An optional parameter to disable the commit statement from being performed at the end of every SQL transaction for this particular function. Setting this parameter to false will result in the commit statement to be performed at the end of every SQL transaction for this particular function. By default, the system has the disableCommit set to true unless changed by this parameter.

note

**Note!**

It should be noted that on recent Oracle versions, the DBLink SQL transaction behaviour has changed, where every single SQL statement for remote database transaction requires a commit or rollback statement in order to close a connection.

**Note!**

It should be noted that on recent Oracle versions, the DBLink SQL transaction behaviour has changed, where every single SQL statement for remote database transaction requires a commit or rollback statement in order to close a connection.

Returns

Null in case of failure the error details can be found in System Log, otherwise a table, holding the SQL select result.

**Example - Using sqlPrepSelect**

0 ) { debug("Found following value in col2:" + tableGet(tab, 0, 0)); } } else { debug("Both primary and secondary database nodes are unavailable"); } }\]\]>

sqlPrepDynamicSelect
--------------------

The `sqlPrepDynamicSelect` function is used when selecting data from database tables with dynamically created SQL statements.

parameters, string DBProfile \[,...\] )\]\]>

**Parameter**

**Description**

`sqlStatement`

SQL string containing one or more parameter placeholders ('?').

The string may also contain variables that substitute any part of the statement such as table- or column names.

note

**Note!**

Validation of sqlStatement is performed in runtime and not during configuration. Make sure that number of placeholders matches the actual number of parameters.

**Note!**

Validation of sqlStatement is performed in runtime and not during configuration. Make sure that number of placeholders matches the actual number of parameters.

`parameter(s)`

Value(s) to bind against parameter placeholders

`DBProfile/s)`

Name of the database profile(s) to use for access

`disableCommit` (Removed since MediationZone 9.3.0.1)

An optional parameter to disable the commit statement from being performed at the end of every SQL transaction for this particular function. Setting this parameter to false will result in the commit statement to be performed at the end of every SQL transaction for this particular function. By default, the system has the disableCommit set to true unless otherwise changed via this parameter.

note

**Note!**

It should be noted that on recent Oracle versions, the DBLink SQL transaction behaviour has changed, where every single SQL statement for remote database transaction requires a commit or rollback statement in order to close a connection.

**Note!**

It should be noted that on recent Oracle versions, the DBLink SQL transaction behaviour has changed, where every single SQL statement for remote database transaction requires a commit or rollback statement in order to close a connection.

Returns

Null in case of failure the error details can be found in System Log, otherwise a table, holding the SQL select result

**Example - Using sqpPrepDynamicSelect**

parameters = listCreate(any, myUDR.aValue); table tab = sqlPrepDynamicSelect(sql, parameters, "Default.myPrimaryDB", "Default.mySecondaryDB"); if ( tab != null ) { if ( tableRowCount(tab) > 0 ) { debug("Found following value in col2:" + tableGet(tab, 0, 0)); } } else { abort("Both primary and secondary database nodes are unavailable"); } }\]\]>

sqlPrepUpdate
-------------

The `sqlPrepUpdate` function is used when updating, inserting or deleting data into a database table.

**Parameter**

**Description**

`sqlStatement`

SQL string containing one or more parameter placeholders ('?')

`parameter(s)`

Value(s) to bind against parameter placeholders

`DBProfile/s)`

Name of the database profile(s) to use for access

Returns

\-1 in case of failure the error details can be found in System Log, otherwise an integer equal to the number of rows updated or inserted

**Example - Using sqpPrepUpdate**