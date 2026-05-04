To open the SQL Loader agent configuration dialog from a workflow configuration, do one of the following:

*   Double-click the agent icon
    
*   Select the agent icon and click the **Edit** button
    

The **Agent Configuration** contains configurations related to the SQL query used for populating the database with data from external files, as well as error handling.

_SQL Loader agent configuration dialog_

**Setting**

**Description**

Database

Profile name of the database that the agent will connect to and forward data to.

The supported database profiles are:

*   MySQL
    
*   Netezza
    
*   PostgreSQL
    
*   SAP HANA
    
*   Sybase IQ
    

SQL Statement

In this field, you enter the SQL statement to be used for specifying where the files containing the data are located, which table in the database the data should be inserted into, as well as the formatting of the data.

See SQL Statements for guidance on writing the statements.

Abort if exception

Select this check box if you want the workflow to abort in case of an exception.