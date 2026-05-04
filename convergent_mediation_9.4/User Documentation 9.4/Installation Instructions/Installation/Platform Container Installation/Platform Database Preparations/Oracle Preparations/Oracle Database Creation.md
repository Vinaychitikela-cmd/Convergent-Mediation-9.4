The creation of the database must be made by the oracle UNIX user, or another UNIX user with the same privileges, on the machine where Oracle is installed. The oracle UNIX user is assumed in this installation.

Make sure that all previously defined directories, specified in the `install.xml` file, exist and are writable for the oracle user, then follow these steps: 

1.  Make sure the environment variables for Oracle are set. See Setting Environment Variables for Platform for more information. 
    
2.  Make sure the Oracle data directories exist. These directories must be owned by the Oracle user. See Properties for Oracle for more information.
    
3.  Configure and start an Oracle listener for the database instance. The working directory for the listener is `ORACLE_HOME/network/admin`.  
    Edit the `listener.ora` file to match what is set in `install.xml`.  
    See Appendix A - Oracle Home Settings for an example.
    
4.  When the listener is configured, it needs to be restarted:  
    `lsnrctl stop`  
    `lsnrctl start`
    
5.  Create the Oracle database instance. The working directory is `oracle`.
    
    `source ./oracle_create_instance.sh`  
    Depending on the hardware and the size of the database, this command may take up to one hour to execute. If no error occurs, the database creation is now complete and the rest of this section can be ignored.
    

note

**Note!**

`oracle_create_instance.sh` is a shell script designed to execute a series of SQL scripts to create the necessary database objects required for MediationZone. The SQL scripts executed by this script include:

*   `oracle_create_db.sql` - Contains the SQL statements to create a database instance with a preconfigured tablespace and redo logs using static file paths and sizes.
    
*   `oracle_create_ts.sql` - Contains the SQL statements to create a tablespace for tables, indexes, and temporary objects.
    
*   `oracle_user.sql` - Contains the SQL statement to create users, roles, and grants the required privileges.
    

**Note!**

`oracle_create_instance.sh` is a shell script designed to execute a series of SQL scripts to create the necessary database objects required for MediationZone. The SQL scripts executed by this script include:

*   `oracle_create_db.sql` - Contains the SQL statements to create a database instance with a preconfigured tablespace and redo logs using static file paths and sizes.
    
*   `oracle_create_ts.sql` - Contains the SQL statements to create a tablespace for tables, indexes, and temporary objects.
    
*   `oracle_user.sql` - Contains the SQL statement to create users, roles, and grants the required privileges.
    

**Hint!**

After the instance creation script is executed, there will be three log files in the `/tmp` directory that can be used for troubleshooting. The `mz.log` file contains Oracle responses from the database creation, the `mzuser.log` file contains Oracle responses from the user creation, and the `mz_db.log` file contains Oracle responses from the table creations.

6.  If the script fails, cleanup the system before the next try:
    
    shutdown immediate SQL> startup mount exclusive restrict; SQL> drop database; SQL> exit\]\]>

If there is a need to change any installation parameter defined in the file `install.xml`, the installation must be restarted from the generation step. See Generation of Oracle Database Definition Files above for more information.