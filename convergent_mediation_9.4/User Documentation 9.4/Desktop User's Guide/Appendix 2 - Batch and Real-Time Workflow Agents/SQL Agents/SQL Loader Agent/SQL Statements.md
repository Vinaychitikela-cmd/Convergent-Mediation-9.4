The format of the SQL statements differs depending on which database type you are using.

For MySQL, Netezza, PostgreSQL, SybaseIQ, and Vertica, the path to the file (stated as `<path to file>` in the code blocks below) can be entered in three different ways:

*   Entering the path explicitly, for example,  `'Users/mine/mypath'`.
    
*   Stating the UDR field containing the path by entering `$(UDR.fullpath)`.
    
*   Stating the MIM value containing the path, for example,  `$(Source_Pathname)` for the Disk agent.
    

MySQL
-----

For remote loading (the file resides in a local directory)

INTO TABLE TABLENAME FIELDS TERMINATED BY ',' LINES TERMINATED BY '\\n';\]\]>

For server-side loading (file resides in the server file system of the database)

INTO TABLE TABLENAME FIELDS TERMINATED BY ',' LINES TERMINATED BY '\\n';\]\]>

Netezza
-------

For remote loading (the file resides in a local directory)

USING (delim ',' REMOTESOURCE 'JDBC')\]\]>

For server-side loading (file resides in the server file system of the database)

USING (delim ',') \]\]>

PostgreSQL
----------

For server-side loading (file resides in the server filesystem of the database)

DELIMITER ',' csv;\]\]>

Stating columns is optional.

note

**Note!**  
Postgres does not support remote file loading.

**Note!**  
Postgres does not support remote file loading.

SAP HANA
--------

For server-side loading (file resides in the server file system of the database)

1.  Create a control file containing code below (this example ctl file name is abc.ctl, abc.txt is the csv file): 
    
2.  Run the workflow with the following command: 
    
    /abc.ctl'\]\]>

note**Note!**  
SAP HANA does not support remote file loading. **Note!**  
SAP HANA does not support remote file loading. 

Sybase IQ
---------

For server-side loading (file resides in the server file system of the database)

FORMAT BCP ESCAPES OFF DELIMITED BY ','\]\]>note

**Note!**  
The Sybase JConnect driver does not support remote file loading.

**Note!**  
The Sybase JConnect driver does not support remote file loading.

Vertica
-------

For server-side loading (file resides in the server file system of the database)

FROM LOCAL '' DELIMITER AS '';\]\]>

If the file contains a header, you can add SKIP 1 to the SQL query, like so:

FROM LOCAL '' DELIMITER AS ''SKIP 1;\]\]>