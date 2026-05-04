Callable Statements enable usage of Stored Procedures with output parameters.

The Callable Statement functions are used execute stored procedures and to manage the results. The `DBErrorUDR` is used to handle SQL errors.

notef8d944e4333c

**Note!**

Please refer to the Notes section on the Database Functions page for details on allowed database data type.

**Note!**

Please refer to the Notes section on the [Database Functions](/wiki/spaces/MD94/pages/352150245/Database+Functions) page for details on allowed database data type.

The following functions for Database Callable Statement described here are:

1

prepareCall
===========

To prepare a call with an out parameter, the Stored Procedure must be defined with the `prepareCall` function.

wide760

**Parameter**

**Description**

`dbProfile`

Name of the database, including the folder name

`sqlProc(?,?)`

Name of the stored procedure, including a question mark for each parameters it requires

**Example - Using sql\_proc**

Definition of a Stored Procedure, declared in the database:

note7496397e4ba3

**Note!**

The number of question marks must match the number of defined parameters in the Stored Procedure.

**Note!**

The number of question marks must match the number of defined parameters in the Stored Procedure.

`captureSQLError`

Optional parameter that controls error handling. If the parameter's value is set to true, any SQL error gets captured, without disrupting the execution. For more information about how to fetch the SQL error code and message, see the section below, getError. This parameter is set to `false` by default.

_isFunction_

Optional parameter that indicates that the call will be made for a stored function. This parameter is set to `false` by default.

_inclResultParam_

Optional parameter that you can set to true to apply a result parameter of `?=` on the JDBC API stored procedure SQL escape syntax. If the isFunction parameter is set to true, the inclResultParam will be set to true by default.

Returns

Callable Statement Identifier. This object is threadsafe and is used when executing calls towards the stored procedure.

execute
=======

The `execute` function maps to the corresponding JDBC API and could differ slightly depending on the JDBC driver.

The function is used for questions and lookups. If the database should be updated, use the function `executeUpdate` instead.

`execute` can handle multiple OUT parameters including a table format.

note4d45f673ea06

**Note!**

The table format OUT parameter is applicable only when using a PostgreSQL database.

**Note!**

The table format OUT parameter is applicable only when using a PostgreSQL database.

To execute a call with the parameters expected by the stored procedure, the parameters must be specified in correct order.

wide760

**Parameter**

**Description**

`csi`

The Callable Statement Identifier that is returned from the `prepareCall` function

`paramN`

The values expected by the stored procedure declared in the `prepareCall` function. Parameters registered as out parameters in the stored procedure must be omitted.

The parameters must have the same type as defined in the stored procedure.

Returns

The returned value is the Result Identifier of the execution. A new object is returned for every call executed.

executeQuery
============

The `executeQuery` function maps to the corresponding JDBC API and could differ slightly depending on the JDBC driver.

The function is used for questions and lookups. If the database should be updated, use the function `executeUpdate` instead.

`executeQuery` cannot handle OUT parameters with some databases because of JDBC driver implementation differences. We recommend that you use `execute` instead, because `execute` supports most OUT parameter types, including `table` format.

To execute a call with the parameters expected by the stored procedure, the parameters must be specified in correct order.

wide760

**Parameter**

**Description**

`csi`

The Callable Statement Identifier that is returned from the `prepareCall` function

`paramN`

The values expected by the stored procedure declared in the `prepareCall` function. Parameters registered as out parameters in the stored procedure must be omitted.

The parameters must have the same type as defined in the stored procedure.

Returns

The returned value is the Result Identifier of the execution. A new object is returned for every call executed.

executeUpdate
=============

The `executeUpdate` function maps to the corresponding JDBC API and could differ slightly depending on the JDBC driver.

The function is used for updating the database.

To execute a call with the parameters expected by the stored procedure, the parameters must be specified in correct order.

wide760

**Parameter**

**Description**

`csi`

The Callable Statement Identifier that is returned from the `prepareCall` function

`paramN`

The values expected by the stored procedure declared in the `prepareCall` function. Parameters registered as out parameters in the stored procedure must be omitted.

The parameters must have the same type as defined in the stored procedure.

Returns

The returned value is the Result Identifier of the execution. A new object is returned for every call executed.

get
===

The `get` function is used to retrieve the result from the executed call.

wide760

**Parameter**

**Description**

`resultIdentifier`

The Result Identifier that is returned from the `executeUpdate` function

`spIndex`

Index of the requested parameter from the stored procedure (type `int`). The first parameter has index 1.

Returns

The value of the out parameter

note1d63941bab9a

**Note!**

The return value must be type casted.

**Note!**

The return value must be type casted.

getUpdateCount
==============

This function returns the number of rows that were affected by the `executeUpdate` function.

wide760

**Parameter**

**Description**

`resultIdentifier`

The Result Identifier that is returned from the `executeUpdate` function

Returns

For **Oracle** databases, it returns this statement: _The number of rows in the database that were affected by the call. If an update exists, -1 will be returned_.

For **MySQL** and **PostgreSQL** databases, it returns this statement: _The number of rows in the database that were affected by the update_. 

getError
========

This function will capture potential SQL errors from the `executeUpdate` function and return a UDR that contains both the error code and the error message.

wide760

**Parameter**

**Description**

`resultIdentifier`

The Result Identifier that is returned from the `executeUpdate` function.

Returns

Returns an error UDR. For more information about the error UDR, see the section below, DBErrorUDR.

If no error occurred, null will be returned.

**Example - Handle error raised by Stored Procedure**

Stored Procedure definition:

110000 THEN RAISE\_APPLICATION\_ERROR(-20001, 'Amount is to high!'); end if; ... end; / APL Code: any s; DatabaseFunctions.DBErrorUDR error; initialize { s = CallableStatement.prepareCall("p.db","UPD\_ITEM(?,?)",true); } consume { ... any result = CallableStatement.executeUpdate(s, id, amount); error = CallableStatement.getError(result); if (error != null) { //handle error if (error.ErrorCode == -20001) { udrRoute(input, "adjust\_amount"); } else { abort(error.ErrorCode + error.ErrorMessage); } } else { //no error -let's proceed int cnt = CallableStatement.getUpdateCount(result); ... } }\]\]>

DBErrorUDRDBErrorUDR
====================

If the `executeUpdate` function generates an SQL error, the `getError` function will generate a `DBErrorUDR`.

The following fields are included in the `DBErrorUDR`:

**Field**

**Description**

`ErrorCode (int)`

The SQL error code.

`ErrorMessage (string)`

The SQL error message.