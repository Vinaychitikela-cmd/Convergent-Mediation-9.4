Database operations are supported via a RESTful HTTP Interface on the Platform.

note

**Note!**

Temporary files are created on the Platform host when the user executes queries via Reference Data Management. These temporary files, which are stored in `$MZ_HOME/tmp/rowset`, are removed automatically when the user session expires. User sessions expire automatically after six (6) hours.

**Note!**

Temporary files are created on the Platform host when the user executes queries via Reference Data Management. These temporary files, which are stored in `$MZ_HOME/tmp/rowset`, are removed automatically when the user session expires. User sessions expire automatically after six (6) hours.

Restful Operations
==================

The tables below describe the various operations that are available for Reference Data Management. 

The service endpoint URI is `http://<Platform host>:<port>/api/v1.`

If encryption is enabled, the URI is `https://<Platform host>:<port>/api/v1`.

For further information about enabling encryption, see Network Security in the System Administrator's Guide.

Basic authentication is used and you must pass user credentials for each RESTful call.

Create and Get Session
----------------------

This operation returns a session id which should be appended to all subsequent API calls where this parameter is applicable.

**Resource path**

/session

**HTTP method**

GET

**Example - Get session**

bash

Close Session
-------------

This operation closes a session. This session id is no longer valid for any subsequent API calls.

**Resource path**

/session/close?sessionid=<sessionid>

**HTTP method**

GET

**Example - Close session**

bash

Get Reference Data Profiles
---------------------------

This operation retrieves a list of all Reference Data profiles that are available to the user.

**Resource path**

/refdatas

**HTTP method**

GET

**Example - Retrieving a list**

bash

Get Metadata
------------

This operation retrieves table metadata that can be used for viewing or to derive parameters for other REST APIs. If the Last Update feature is enabled, the values stored in the most recent Last Update user and timestamp column are retrieved as well. The result is returned synchronously.

**Resource path**

/refdatas/<Reference Data profile>/table/<table name>?sessionid=<session id>

**HTTP method**

GET

**Example - Get metadata**

bash

Get Query
---------

This operation executes database queries on a specific Reference Data profile and database table. The query is performed asynchronously and control is returned immediately. You can retrieve the result of the query by using `/rowset/<rowset number>?sessionid=<session id>`. This operation requires Input parameters that are passed in a JSON format as part of the HTTP message body.

note

**Note!**

Any ongoing query process running on the same session will be aborted and a new process for the latest query will be executed.

This operation will clear any uncommitted changes saved in the same session.

**Note!**

Any ongoing query process running on the same session will be aborted and a new process for the latest query will be executed.

This operation will clear any uncommitted changes saved in the same session.

**Resource path**

/refdatas/<Reference Data profile>/table/<table name>/rowset?sessionid=<session id>

**HTTP method**

PUT

**Body**

This is where the executeQuery is included. The executeQuery JSON payload includes these options:

1.  rowsPerPage - the max number of rows (Data Set size) that are allowed in a `rowset` of the retrieved result.
    
2.  selectedColumns - allows for specific columns to be selected.
    
3.  filterExpression - allows optional definition of query expressions. The query will match all of the specified query expressions.
    

**Example - Get query without query expression in JSON payload body**

bash

**Example - Get query with query expression in JSON payload body**

bash\="},{"col":"LAST\_NAME","expr":"Smith","op":"not like"}\]}}'\]\]>

**Example - Get query using a JSON payload file**

bash

**Example.json file**

json

Get Data Sets
-------------

Data sets can be retrieved once downloaded to the file system of the Platform. This operation returns a data set for the given rowset (sequence number). The total number of available data sets can be queried with the `Get Status` operation.

**Resource path**

/rowset/<rowset number>?sessionid=<session id>

**HTTP method**

GET

**Example - Get data sets**

bash

Get Status
----------

This operation returns a status message. It can be used to retrieve active processes and to query the number of available rows, data sets, and the status of imports and exports. If the Last Update feature is enabled, the values stored in the most recent Last Update user and timestamp column are retrieved as well.

**Resource path**

/status?sessionid=<session id>

**HTTP method**

GET

**Example - Get status**

bash

Abort Process
-------------

This operation requests the active process to abort.

note**Note!**

To prevent a user from initiating another operation before the first operation initiated is complete, `Abort Process` can be used before an operation is complete. **Note!**

To prevent a user from initiating another operation before the first operation initiated is complete, `Abort Process` can be used before an operation is complete. 

**Resource path**

/status/abort?sessionid=<session id>

**HTTP method**

GET

**Example - Get status**

bash

Table Export
------------

This operation performs a database table export. Input parameters are passed in a JSON format as part of the HTTP message body. 

**Resource path**

/refdatas/<Reference Data profile>/table/<table name>/download?sessionid=<sessionid> 

**HTTP method**

POST

**Body**

This is where the exportParams are included. The exportParams JSON payload includes these options:

1.  opts
    
    1.  textQualifier - designated as double quotes by default.
        
    2.  separator - designated as a comma by default.
        
    3.  extent - designated as `all` by default.
        
        1.  all - export all rows in the table.
            
        2.  selected - export rows from the result of `Get Query`.
            
2.  selectedColumns - allows for specific columns to be selected.
    

note**Note!**

For the `extend` option, `selected` value is only applicable when `Get Query` is applied prior `Table Export`. **Note!**

For the `extend` option, `selected` value is only applicable when `Get Query` is applied prior `Table Export`. 

**Example - Table export without options**

bash Export.csv\]\]>

**Example - Table export with options**

bash Export.csv\]\]>

Table Import
------------

This operation performs a database table import. Input parameters are passed in a JSON format as part of the form-data in the HTTP message body.

**Resource path**

/refdatas/<Reference Data profile>/table/<table name>/upload?sessionid=<sessionid> 

**HTTP method**

POST

**Body**

This is where the file and the input parameters are included. The exportParams format includes these options:

1.  textQualifier - designated as double quotes by default.
    
2.  separator - designated as a comma by default.
    
3.  opts - designated as `append` by default.
    
    1.  append - imported rows are appended to the table.
        
    2.  truncate - the existing data in the table are truncated before the import is executed.
        
4.  force - designated as `false` by default.
    

**Example - Table import without options**

bash

**Example - Table import with options**

bash

Save Changes
------------

This operation saves data modification (insert/update/delete). Changes are saved within the client session. Input parameters are passed in a JSON format as part of the HTTP message body. 

note**Note!**

`tableName` and `refProfile` are mandatory in order to save. A single table can be modified in a single session only.  **Note!**

`tableName` and `refProfile` are mandatory in order to save. A single table can be modified in a single session only.  note**Note!**

The save operation is supported either on Oracle (based on the ROWID pseudo column) or non-Oracle type tables containing a Primary Key constraint. Non-Oracle tables without a Primary Key are not supported for data modifications. **Note!**

The save operation is supported either on Oracle (based on the ROWID pseudo column) or non-Oracle type tables containing a Primary Key constraint. Non-Oracle tables without a Primary Key are not supported for data modifications. 

**Resource path**

/save?sessionid=<session id> 

**HTTP method**

PUT

**Body**

This is where the dataEdits are included. The dataEdit JSON payload includes these options:

1.  refProfile - Reference Data Management Profile.
    
2.  tableName - Database table name.
    
3.  updates - modification parameters.
    
    1.  action - to specify the type of modification.
        
        1.  insert - insert a new row to the table.
            
        2.  update - edit an existing row in the table.
            
        3.  delete - delete an existing row in the table.
            
    2.  ids - to specify column value pairs of primary key(s).
        
        1.  column - private key column name.
            
        2.  value - private key value for the respective column.
            
    3.  values - to specify column value pairs to be inserted/updated.
        
        1.  column - column name to be inserted/updated.
            
        2.  value - insert/update value for the respective column.
            

note

**Note!**

When inserting a row, specifying a pseudo `ids` column value pair allows `Cancel Changes` to be applied to that specific insert row modification.

**Note!**

When inserting a row, specifying a pseudo `ids` column value pair allows `Cancel Changes` to be applied to that specific insert row modification.

**Example - Save changes with a JSON payload body**

bash

**Example - Save changes using a JSON payload file**

bash

**Example.json**

json

Commit Changes
--------------

This operation applies saved edits in the database and commits the work in case of success. You can use `force` commit in case of errors. If the Last Update feature is enabled, the user name and modification timestamp values for insert/update modifications are stored in the Last Update columns specified in the Reference Data Management Profile. The Last Update information is used by the `Get Status` operation to retrieve the most recent Last Update user and timestamp.

**Resource path**

/save/commit?force=<true|false>&sessionid=<session id> 

**HTTP method**

GET

**Example - Commit changes**

bash

List Changes
------------

This operation returns a list of the modifications saved.

**Resource path**

/save/list?sessionid=<session id>

**HTTP method**

GET

**Example - List changes**

bash

Cancel Changes
--------------

This operation cancels the changes made from being saved. Input parameters are passed in a JSON format as part of the HTTP message body.

note**Note!**

Pseudo Primary Keys for inserted rows can be included in the `Save Changes` operation to allow the cancel function for a specific insert row modification. **Note!**

Pseudo Primary Keys for inserted rows can be included in the `Save Changes` operation to allow the cancel function for a specific insert row modification. note**Note!**

`SaveSize` in the `Cancel Changes` response indicates the number of changes remaining. **Note!**

`SaveSize` in the `Cancel Changes` response indicates the number of changes remaining. 

**Resource path**

/save/cancel?sessionid=<session id>

**HTTP method**

PUT

**Body**

This is where the dataEdits are included. The dataEdit JSON payload includes these options:

1.  scope - specify the scope of changes to be canceled.
    
    1.  single - allow only specific modifications identified by `ids` to be cancelled.
        
    2.  all - allow all the modifications to be canceled.
        
2.  ids - to specify column value pairs of primary key(s). This is only required when the `scope` is `single`.
    
    1.  column - private key column name.
        
    2.  value - private key value for the respective column.
        

**Example - Cancel changes**

bash

Show Demo Query
---------------

This operation shows an example JSON payload format that applies for a `Get Query` operation. 

**Resource path**

/demo/queryRequestParameters

**HTTP method**

GET

Show Demo Changes
-----------------

This operation shows an example JSON payload format that applies for a `Save Changes` operation. 

**Resource path**

/demo/dataEditRequestParameters

**HTTP method**

GET