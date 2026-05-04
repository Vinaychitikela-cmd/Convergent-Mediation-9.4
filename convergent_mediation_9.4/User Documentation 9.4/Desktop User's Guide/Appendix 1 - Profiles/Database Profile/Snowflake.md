This section contains information that is specific to the database type Snowflake.

Supported Functions
-------------------

 The Snowflake Server database can be used with:

*   sqlExec Function (APL)
    
*   SQL Collection/Forwarding Agents
    

Preparations
------------

The drivers that are required to use the Snowflake database are bundled with the software and no additional preparations are required.

Advanced Connection Configuration for Snowflake
-----------------------------------------------

The **Advanced Connection Setup** is used for Snowflake configurations.

To make the **Connection String** text area and the **Notification Service** text field appear, select the **Advanced Connection Setup** radio button. The **Username**, **Password** and **Database** **Type** fields will remain.

_Database Profile Configuration - Advanced Connection Setup for Snowflake_

Setting

Description

Connection String

In this field you should enter the following string:

/\]\]>

Notification Service

This field is not applicable for the Snowflake db.

note

**Note!**

When using the Snowflake JDBC driver, you might encounter the following exception:

To resolve the issue, you can override the default result format for JDBC by setting the JDBC\_QUERY\_RESULT\_FORMAT property. Use the following ALTER statements to set the property at the account or user level:

SET JDBC\_QUERY\_RESULT\_FORMAT='JSON';\]\]>

See this [Snowflake Community Article](https://community.snowflake.com/s/article/Getting-java-lang-NoClassDefFoundError-for-class-RootAllocator) for more information regarding this error.

**Note!**

When using the Snowflake JDBC driver, you might encounter the following exception:

net.snowflake.client.jdbc.SnowflakeSQLException: JDBC driver internal error: exception creating result java.lang.NoClassDefFoundError: Could not initialize class net.snowflake.client.jdbc.internal.apache.arrow.memory. RootAllocator at net.snowflake.client.jdbc.SnowflakeResultSetSerializableV1.create(Snowflake ResultSetSerializa bleV1.java:586).

To resolve the issue, you can override the default result format for JDBC by setting the JDBC\_QUERY\_RESULT\_FORMAT property. Use the following ALTER statements to set the property at the account or user level:

ALTER ACCOUNT SET JDBC\_QUERY\_RESULT\_FORMAT='JSON';
ALTER USER <user\_name> SET JDBC\_QUERY\_RESULT\_FORMAT='JSON';

See this [Snowflake Community Article](https://community.snowflake.com/s/article/Getting-java-lang-NoClassDefFoundError-for-class-RootAllocator) for more information regarding this error.