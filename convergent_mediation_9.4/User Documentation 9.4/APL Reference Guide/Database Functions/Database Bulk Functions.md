The Database Bulk functions enable you to bundle multiple queries into one SQL statement. This significantly improves the throughput due to reduced need for context switching and network traversals. The functions are intended for use in batch usage only.

Making an SQL Query
-------------------

When making an SQL query, it must follow a certain format, and the order of the columns in the query must remain the same in the statement as in the `where_clause`.

**Example - Statement sample**

Select A, B, C from Test\_Table

The `where_clause` argument for the `sqlBulkPrepareStatement`. For further information, see the section below, sqlBulkPrepareStatement.

A=? and B=? and C=?

The function adds a "WHERE" to the end of the statement and an "AND" between the `static_where_clause` and the `where_clause` statements. An "OR" is added between each `where_clause` statement.

The lookup SQL query next shows one `static_where_clause` and two `where_clause`.

If the `where_clause` in the SQL statement contains a range condition instead of an exact lookup key, the intended result cannot directly be associated back to the UDRs. Instead, a result based on the significant columns will be returned. The result rows matching the range condition must be associated back to the UDRs using APL code. For further information, see the lookup query example below.

The following functions for Database Bulk are described here:

33falsenonelisttrue

### sqlBulkPrepareStatement

This function prepares the query. A JDBC connection is created, and the `bulkSize` is set.

The returned object is a mandatory parameter to the `sqlBulkExecuteQuery()` function and is needed for the execution of the lookup SQL query.

**Parameter**

**Description**

`dbProfile`

Name of the database where the table resides

`statement`

Statement to send to the database

`static_where_clause`

The static\_where\_clause of the SQL statement stays the same throughout the batch mode execution

`where_clause`

The where\_clause of the SQL statement principal.

The where\_clause columns that are to be considered significant must correspond with the columns in the select statement. For example, when statement reads "select A, B and C from X", where A and B is significant, the where\_clause must begin with "A=? and B=?".

`bulkSize`

The size of the bundled lookup SQL query, that is the number of UDRs with a unique UDR key to be bundled. The ideal `bulkSize` depends on database table characteristics such as structure and number of rows.

`significantColumns`

This parameter indicates which columns in the select statement are significant to tie a result row to its context (UDR).

All columns to be used as significant columns must be included in SQL search condition, and they must be used in the same order as in the search condition. For example, when using an incoming UDR as context and a search condition matching its IMSI field, using significant columns = 1 ties all matching rows to this UDR, namely, all rows with the same IMSI as that carried by the UDR.

`totalColumns`

The total number of columns in the statement

`timeout`

The least time interval, in milliseconds, the workflow will allow before a database bulk lookup will be done

`disableCommit`

(Deprecated from MediationZone 9.3.0.1)

An optional parameter to disable the commit statement from being performed at the end of every SQL transaction for this particular function. Setting this parameter to false will result in the commit statement to be performed at the end of every SQL transaction for this particular function. By default, the system has the disableCommit set to true unless otherwise changed via this parameter.

note

**Note!**

It should be noted that on recent Oracle versions, the DBLink SQL transaction behaviour has changed, where every single SQL statement for remote database transaction requires a commit or rollback statement in order to close a connection.

**Note!**

It should be noted that on recent Oracle versions, the DBLink SQL transaction behaviour has changed, where every single SQL statement for remote database transaction requires a commit or rollback statement in order to close a connection.

Returns:

The returned object is a “Prepared Statement” object containing the added parameters, a prepared result list and a maintained contexts list. This object is a mandatory parameter to the `sqlBulkExecuteQuery()` function and is needed for the execution of the SQL query.

**Example - Lookup query**

Lookup query with one of the `where_clause` conditions without an exact lookup key.

To prepare a query:

The call to the function and the values for the above example:

The call to the APL function:

### sqlBulkExecuteQuery

When a UDR enters `sqlBulkExecuteQuery` the first met criteria of `bulkSize` or `timeout` triggers the database bulk lookup.

The start of the timeout interval will be reset when a database query is done regardless if the last query was due to reached `bulkSize` or `timeout`.

Next timeout occasion is calculated by adding the time of the last database lookup to the current `timeout` value.

sqlBulkExecuteQuery(any ps, any context , any value1, any value2, ...)\]\]>

**Parameter**

**Description**

`ps`

The object returned from a call to the `sqlBulkPrepareStatement()`

`context`

A context string, usually the UDR routed to the node

`values`

A number of values to populate the query

Returns:

A list containing objects that in their turn contains a context object and a result list. This object is a mandatory parameter to the `sqlBulkResult*` functions.

**Example - Using sqlBulkExecuteQuery**

The call to the function and the values for the example above, Example - Lookup Query:

Call to the APL function:

result = sqlBulkExecuteQuery(pStatement, myUDR, 10,2,3); }\]\]>

The function executes the SQL query before the `bulkSize` is reached.

sqlBulkDrain(any ps)\]\]>

**Parameter**

**Description**

`ps`

A `preparedStatement` object returned by the `sqlBulkPrepareStatement()`, containing among others a result list and a maintained contexts list.

Returns:

A list containing objects that in their turn contain a context object and a list with results.

### sqlBulkResultGetContext

The function finds the context object from one result object in the list returned either by the `sqlBulkExecuteQuery()` or the `sqlBulkDrain()` functions.

**Parameter**

**Description**

`presult`

A result object from the list returned by the `sqlBulkExecuteQuery()` or the `sqlBulkDrain()` functions

Returns:

The context object associated with the `presult` parameter

### sqlBulkResultGetSize

The function states the size of a result object in the list returned from the `sqlBulkExecuteQuery()` or the `sqlBulkDrain()` functions.

**Parameter**

**Description**

`presult`

A result object from the list returned by the `sqlBulkExecuteQuery()` or the `sqlBulkDrain()` functions

Returns:

An integer representing the size of the result

### sqlBulkResultGetValue

The function gets a result value from a result object in the list returned by either the `sqlBulkExecuteQuery()` or the `sqlBulkDrain()` functions.

**Parameter**

**Description**

`presult`

A result object from the list returned by the `sqlBulkExecuteQuery()` or the `sqlBulkDrain()` functions

`index`

The index of the result table

`column`

The column number

Returns:

The value of the result object

### sqlBulkElapsedNanoTime

This function accumulates the time of the execution of the database queries that is end time of execution minus start time of execution.

**Parameter**

**Description**

Returns:

A long integer representing the accumulated nanoseconds.

### sqlBulkClose

The function closes down the database connection as well as the SQL statement. If the `sqlBulkClose` is not called the connection will be closed when the workflow stops.

**Parameter**

**Description**

`ps`

A preparedStatement object returned by the `sqlBulkPrepareStatement()`, containing among others a result list and a maintained contexts list

Returns:

Nothing

Example Workflow
----------------

The example shows a basic workflow where a Database Bulk lookup with a range condition is performed.

_Workflow editor_

Prerequisites
-------------

To use the sqlBulk related APL commands there must be a database profile configuration prepared. For further information, see Database Profile.

_Database profile example_

Decoder\_1 Agent
----------------

The incoming UDRs contains name and number to 10 people.

Analysis\_1 Agent
-----------------

The Analysis agent does the database bulk lookup. In this case, the number of calls made by the people listed in the incoming UDRs.

When the bulksize is reached (in this case 10) the query to the database selected in the database profile is made.

resultList ) { if( resultList == null ) { // Do nothing return; } int i=0; // Iterate the results returned from the database while( i < listSize( resultList )) { any result = listGet( resultList, i ); i=i+1; // A string to populate with results from the database query string myTotalValue; int resultSize = sqlBulkResultGetSize(result); // At end of the iteration the myTotalValue will contain a // comma separated usageMin value string with values meeting int index = 0; while(index < resultSize){ // Populate myTotalValue with result if it met range condition int usageMinValue = (int) sqlBulkResultGetValue(result, index, 3); // In this test the range condition is set to a constant value. if( usageMinValue >= 10 ){ myTotalValue = myTotalValue+","+usageMinValue; } index = index +1; } InternalUDR iUdr = (InternalUDR) sqlBulkResultGetContext( result ); // Assign the populated array to the usageMin iUdr.usagemin = myTotalValue; udrRoute( iUdr ); } }\]\]>

The database lookups are in this example done in a database table with a content shown here:

_Database table_

Encoder\_1 Agent
----------------

When the encoder has encoded the information from the analysis agent the result sent to the disk out agent is shown here: