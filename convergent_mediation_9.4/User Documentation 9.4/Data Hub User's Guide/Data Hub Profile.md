The Data Hub profile is used by the Data Hub Forwarding Agent  and Data Hub Task Agent  to connect to an Impala database via Cloudera JDBC, and an HDFS. This profile is also used to map the input UDRs to the Data Hub forwarding and an Impala database table. 

Data Hub Query  also uses the profile to access the data stored in the Impala database.

The Data Hub profile is loaded when you start a workflow that relies on it. Changes to the profile become effective when you restart the workflow.

Configuration
=============

To create a new Data Hub profile configuration, click the **New Configuration** in the Configuration view and select **Data Hub Profile** from the **Configurations** browser.

The contents of the menus in the menu bar may change depending on which configuration type that has been opened in the currently active tab. The Data Hub profile uses the standard menu items and buttons that are visible for all configurations, and these are described in Configuration View .

Impala Tab
----------

The Impala tab contains connection settings for the Impala database.

_Data Hub profile configuration - Impala tab_

**Setting**

**Description**

Host

Enter the hostname or the IP address of the Impala database.

Port

Enter the port number that is configured for the connection into the Impala database.

Enable TLS

Allows the user to enable the TLS functionality for the connection to the Impala database.

Allow Self Signed Cert

Checkbox to enable the usage of Self Signed Certificates. If this checkbox is selected, both Trust Store File Path and Trust Store Password will be disabled.

Trust Store File Path

Enter the location of the trust store file. This path is used to store certificates from other Certified Authorities. The setup is required to establish a successful connection at the client side.

note

**Note!**

This field is enabled when the **Enable TLS** checkbox is selected.

However, when the **Allow Self Signed Cert** checkbox is selected, this field is disabled.

**Note!**

This field is enabled when the **Enable TLS** checkbox is selected.

However, when the **Allow Self Signed Cert** checkbox is selected, this field is disabled.

Trust Store Password

Enter the passphrase of the trust store file. This password is used to access the certificates stored in the trust store.

note

**Note!**

This field is enabled when the **Enable TLS** checkbox is selected.

However, when the **Allow Self Signed Cert** checkbox is selected, this field is disabled.

**Note!**

This field is enabled when the **Enable TLS** checkbox is selected.

However, when the **Allow Self Signed Cert** checkbox is selected, this field is disabled.

Key Store File Path

Enter the location of the key store file. This path is used to store your credential. This is required when setting up the server side on the SSL. 

note

**Note!**

This field is enabled when the **Enable TLS** checkbox is selected.

**Note!**

This field is enabled when the **Enable TLS** checkbox is selected.

Key Store Password

Enter the passphrase of the key store file. This password is used to access the credentials stored in the key store.

note

**Note!**

This field is enabled when the **Enable TLS** checkbox is selected.

**Note!**

This field is enabled when the **Enable TLS** checkbox is selected.

Database Name

Click the **Refresh** button next to **Database Name** to retrieve a list of available databases and then select a database from the drop-down menu. The **Tables Mapping** tab will appear.

Refresh

Click this to retrieve a list of available databases.

Test Connection

Click to test the JDBC connection to the Impala database.

HDFS Tab
--------

The HDFS tab contains the properties required for the connection to HDFS as well as properties for staging paths.

_Data Hub profile configuration - HDFS tab_

**Setting**

**Description**

HDFS URI

Enter the URI of the HDFS NameNode.

Staging Path

Enter the absolute path to an existing directory on the HDFS. This directory will be used as a staging directory for the data.

MZ Temp Path

Enter the path for temporarily storing the files locally before it is inserted into the HDFS staging directory.

Create Directory

Select this to create the **MZ Temp Path** directory if it does not exist. 

Advanced Tab
------------

The Advanced tab contains the properties needed for Data Hub agent to connect to any Cloudera configurations that has LDAP and Kerberos enabled.

_Data Hub profile configuration - Advanced tab_

See the text in the Properties field for further information about the other properties that you can set.

note

**Kerberos JVM**

Due to the behavior of the Kerberos JVM, Data Hub profiles and agents that will interface with a Kerberos-enabled Cloudera must be configured to run on the same EC.

**Kerberos JVM**

Due to the behavior of the Kerberos JVM, Data Hub profiles and agents that will interface with a Kerberos-enabled Cloudera must be configured to run on the same EC.

note

**Kerberos Keytab**

You will need to ensure the _.keytab_ file is located in the same host as the EC that will be running the workflow with the Data Hub agent.

**Kerberos Keytab**

You will need to ensure the _.keytab_ file is located in the same host as the EC that will be running the workflow with the Data Hub agent.

Tables Mapping Tab
------------------

_Data Hub profile configuration - Tables Mapping tab_

**Setting**

**Description**

Table

Select a database table from the drop-down list. The name of the table columns and their data type will appear.

**Hint!**

You can map more than one table to a UDR type. This makes it possible to use the same profile for multiple Data Hub agents.

note

**Note!**

If you have created a new table that appears to be missing in the drop-down list, click the **Refresh** button in **Impala** tab and then reselect the database. The table should now be listed.

**Note!**

If you have created a new table that appears to be missing in the drop-down list, click the **Refresh** button in **Impala** tab and then reselect the database. The table should now be listed.

UDR Type

Click the **Browse** button and then select a UDR type that will be routed to a Data Hub agent. For information about Ultra types that can be mapped to Impala types, see [https://infozone.atlassian.net/wiki/spaces/MD94/pages/352116593/Data+Hub+Profile#Compatible-Types](https://infozone.atlassian.net/wiki/spaces/MD94/pages/352116593/Data+Hub+Profile#Compatible-Types) below.

Auto Map

Click this button to automatically map UDR fields and database columns with identical names. The automatic mapping is not case-sensitive. If a field cannot be mapped, the current value in the **UDR Field** column remains unchanged.

Column

The name of the columns in the selected table.

Type

This displays a list of valid Impala types based on the **Column** in the selected table. Each column must be mapped against a type. For information about Ultra types that can be mapped to Impala types, see [https://infozone.atlassian.net/wiki/spaces/MD94/pages/352116593/Data+Hub+Profile#Compatible-Types](https://infozone.atlassian.net/wiki/spaces/MD94/pages/352116593/Data+Hub+Profile#Compatible-Types) below.

UDR Field

Select a UDR field from the drop-down list. This represents selectable fields available based on the selected **UDR Type** above.

Date Hint

Select the date format to be stored in the table. This is required for a partition column. A date in the Ultra format can be stored as _INT_, _BIGINT_ and _SMALLINT_ types.

When the column is a partition, you must select the corresponding date format from this drop-down list:

*   yyyyMMddHH - e g 2018123013
    
*   yyyyMMdd - e g 20181230
    
*   yyyyMM - 201812
    
*   yyyy - 2018
    

The selected format determines the granularity of date pickers in the Web UI.

When you change the **Date Hint** value of a partition column for an existing profile, make sure to review the settings of Data Hub task workflows that depend on the updated profile and table.

**Warning!**

If the table already contains data when you change the **Date Hint** of a partition column, the Data Hub task agent will fail to delete any of the partitions. To resolve this issue you must manually delete the partitions that contain the old format, such as using Cloudera Hue. The SQL statement example below will delete the partitions from a table called `cw_carrier_voice_mis`.

**Example - SQL statement to partition**

sql

When the UDR fields do not have names that match the database columns, you can map these manually by clicking the corresponding cell and selecting the field from a drop-down list. 

### Compatible Types

The following table shows allowed mappings of Impala types to Ultra types.

Impala Type

Impala Range

Ultra Type

Ultra Range

_STRING_

Maximum of 32,767 bytes

_string_

Unlimited

_INT_

\-2147483648 to +2147483647

_int_

\-2,147,483,648 to +2,147,483,647

_short_

\-32,768 to +32,767

_byte_

\-128 to +127

_FLOAT_

1.40129846432481707e-45 to 3.40282346638528860e+38  
(positive or negative)

_float_

1.40129846432481707e-45 to 3.40282346638528860e+38  
(positive or negative)

_DOUBLE_

4.94065645841246544e-324d to 1.79769313486231570e+308  
(positive or negative)

_double_

4.94065645841246544e-324d to 1.79769313486231570e+308d  
(positive or negative)

_float_

1.40129846432481707e-45 to 3.40282346638528860e+38  
(positive or negative)

_BOOLEAN_

TRUE or FALSE

_boolean_

true or false

_BIGINT_

\-9223372036854775808 to +9223372036854775807

_long_

\-9223372036854775808 to +9223372036854775807

_int_

\-2,147,483,648 to +2,147,483,647

_short_

\-32,768 to +32,767

_byte_

\-128 to +127

_REAL_

4.94065645841246544e-324d to +1.79769313486231570e+308  
(positive or negative)

_double_

4.94065645841246544e-324d to 1.79769313486231570e+308d  
(positive or negative)

_SMALLINT_

\-32768 to +32767

_short_

\-32,768 to +32,767

_byte_

\-128 to +127

_TINYINT_

\-128 to +127

_byte_

\-128 to +127

_TIMESTAMP_

YYYYMMDDHH

_date_

yyyyMMddHH