A special table type is used to handle database table lookups with optional caching in memory. All of the following column references may be either numeric (column index, starting at 0) or string (column name).

The table lookup only supports int, string, and date types.

note

**Note!**

For MS SQL, the column type timestamp is not supported in tables accessed by MediationZone. Use column type datetime instead. 

Please refer to the Notes section in the Database Functions page for details on allowed database data type.

**Note!**

For MS SQL, the column type timestamp is not supported in tables accessed by MediationZone. Use column type datetime instead. 

Please refer to the Notes section in the [Database Functions](/wiki/spaces/MD94/pages/352150245/Database+Functions) page for details on allowed database data type.

The following functions for the Database Table described here are:

22falsedefaultlisttrue

sqlExec
-------

The sqlExec function is used when updating and inserting data into tables. It returns an integer value stating how many rows were updated/inserted. SQL errors will cause runtime errors (the workflow aborts).

wide1800

**Parameter**

**Description**

`dbProfile`

Name of the database where the table resides, including folder name.

`sqlQuery`

SQL query to send to the database. Note that SQL statements must not end with ';'. Calls to stored procedures must be embedded in blocks.

**Examples - Valid for Oracle databases**

" "BEGIN ; END;"\]\]>

Returns

An integer equaling the number of rows updated or inserted.

tableCreate
-----------

Returns a table that holds the result of a database query. SQL errors in the table lookup will cause runtime errors (workflow aborts).

wide1800

**Parameter**

**Description**

`dbProfile`

Name of the database where the table resides.

`sqlQuery`

SQL query to send to the database. Note that SQL statements must not end with ';'. Only columns of type number, date and string are supported.

`disableCommit`

(Removed since MediationZone 9.3.0.1)

An optional parameter to disable the commit statement from being performed at the end of every SQL transaction for this particular function. Setting this parameter to false will result in the commit statement to be performed at the end of every SQL transaction for this particular function. By default, the system has the disableCommit set to true unless otherwise changed via this parameter.

note**Note!**

It should be noted that on recent Oracle versions, the DBLink SQL transaction behaviour has changed, where every single SQL statement for remote database transaction requires a commit or rollback statement in order to close a connection.

In addition, Redshift users should set this to false as every statement needs to be committed. **Note!**

It should be noted that on recent Oracle versions, the DBLink SQL transaction behaviour has changed, where every single SQL statement for remote database transaction requires a commit or rollback statement in order to close a connection.

In addition, Redshift users should set this to false as every statement needs to be committed. 

Returns

A table

**Example - Using tableCreate**

To avoid performance problems, the table must be read from the database as seldom as possible. For instance, once for each workflow invocation.

kustoTableCreate
----------------

The kustoTableCreate function looks up information in Kusto databases. The resulting table is of the same type as that resulting from tableCreate, meaning that it can be used together with functions such as tableLookup, tableGet etc.

The format of this function is the following: 

wide1800

**Parameter**

**Description**

profileName

The name of the profile used. This should be an Azure Profile of the type Azure Data Explorer.

databaseName

The name of the database in Azure. The cluster name is specified in the Azure profile.

query

The query to apply to the database in question. This is written in the Kusto Query Language, see example below.

**Example - Using kustoTableCreate**

The Kusto data types will be interpreted as the following types in the resulting table object:

**Azure Type**

**APL Type**

bool

boolean

datetime

date

dynamic

string

int

int

long

long

real

bigdec

string

string

decimal

bigdec

timespan

string

tableCreateIndex
----------------

Creates an index for one or several columns of a table. This will greatly increase the efficiency of subsequent tableLookup calls on these columns using the equality operator. If the column already has an index, this function has no effect.

note

**Note!**

An index will not be created unless there are at least five rows in the table.

**Note!**

An index will not be created unless there are at least five rows in the table.

wide1800

**Parameter**

**Description**

`tableValue`

A table object

`columnN`

A column index (starting with 0 for the first column), or name for which to create an index. At least one column must be specified.

Returns

Nothing

**Example - Using tableCreateIndex**

tableGet
--------

The tableGet function returns the value of a table entry. The value is returned as an any object, which means the returned value is of the same type as the value extracted.

wide1800

**Parameter**

**Description**

`tableValue`

A table object

`row`

The row index. The first row is indexed 0 (zero).

`column`

Column index or name. The first column is indexed 0 (zero).

Returns

Any depending on the column type

tableLookup
-----------

The tableLookup function returns a table containing all the rows of the original table matching the specified column value(s). At least one pair of (column, operator, value) group must be specified.

wide1800

**Parameter**

**Description**

`tableValue`

A table object

`columnN`

Column index or name. The first column is indexed 0 (zero).

`operatorN`

Operator specifying the range of the requested values. Possible operators are:

*   \=
    
*   !=
    
*   \>
    
*   <
    
*   <=
    
*   \>=
    
*   between - Requires two operands, ( `valueN, valueNa` ).
    
*   not between - Requires two operands, ( `valueN, valueNa` ).
    
*   starts with - The operator can only be applied to string columns.
    

`valueN/ValueNa`

Value(s) matching `columnN` and `operatorN`

Returns

A table matching the query

**Example - Using tableLookup**

The following example looks for a specific entry in the in-memory table returned by the preceding tableCreate command.

0) { // At least one entry found. } else { // No entry found. } }\]\]>note

**Note!**

When a column is of date type, the matching values must contain date, time, and timezone, as demonstrated in the example below.

**Note!**

When a column is of date type, the matching values must contain date, time, and timezone, as demonstrated in the example below.

**Example - Using tableLookup When a Column is of Date Type**

0) { // At least one entry found. } else { // No entry found. } }\]\]>

tableRowCount
-------------

The tableRowCount function returns the number of rows in a table.

wide1800

**Parameter**

**Description**

`tableValue`

A table object

Returns

An integer stating the number of rows found.

tableGetMetaInfo
----------------

The tableGetMetaInfo function returns the column name, column type, index status and table name.

wide1800 tableGetMetaInfo(table tableValue);\]\]>

**Parameter**

**Description**

`tableValue`

A table object

Returns

A list where each element is of type `ColumnMetaInfoUDR`.

note

**Note!**

For Oracle database, ‘tableName’ and ‘isIndex’ values are not supported.

**Note!**

For Oracle database, ‘tableName’ and ‘isIndex’ values are not supported.

note

**Note!**

The `tableGetMetaInfo` function does not support table objects returned from the [https://infozone.atlassian.net/wiki/spaces/MD94/pages/352184707/Database+Table+Functions#kustoTableCreate](https://infozone.atlassian.net/wiki/spaces/MD94/pages/352184707/Database+Table+Functions#kustoTableCreate) function or from the Shared Table Profile (`tableCreateShared` and `tableRefreshShared`).

**Note!**

The `tableGetMetaInfo` function does not support table objects returned from the [https://infozone.atlassian.net/wiki/spaces/MD94/pages/352184707/Database+Table+Functions#kustoTableCreate](https://infozone.atlassian.net/wiki/spaces/MD94/pages/352184707/Database+Table+Functions#kustoTableCreate) function or from the [Shared Table Profile](/wiki/spaces/MD94/pages/352139812/Shared+Table+Profile#APL) (`tableCreateShared` and `tableRefreshShared`).

**Example - Using tableGetMetaInfo**

columnInfoList = tableGetMetaInfo(myTab); // Get the number of columns. int columnCount = listSize(columnInfoList); // Get the meta info of the first column ColumnMetaInfoUDR firstColInfo = listGet(columnInfoList, 0); string colName = firstColInfo.columnName; // get column name string colType = firstColInfo.columnType; // get column type boolean isIdx = firstColInfo.isIndex; // get index status (boolean type) string tblName = firstColInfo.tableName; // get table name\]\]>note

**Note!**

ColumnType format follows Data Types format.

**Note!**

ColumnType format follows [Data Types](/wiki/spaces/MD94/pages/352118272/Data+Types) format.