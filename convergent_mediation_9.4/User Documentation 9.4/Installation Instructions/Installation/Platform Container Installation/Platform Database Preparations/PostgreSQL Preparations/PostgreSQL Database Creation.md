The creation of the database must be made by the postgres UNIX user, or another UNIX user with the same privileges, on the machine where PostgreSQL is installed. The postgres UNIX user is assumed in this installation.

1.  Configure the PostgreSQL database to allow a remote client connection to the database. The working directory is `$PGDATA`.
    
    Edit the `pg_hba.conf` file to match the settings in `install.xml`.  
    See Appendix C - PostgreSQL HBA Settings for an example.
    
2.  When the files have been configured, the PostgreSQL database needs to be restarted.
    
3.  Create the PostgreSQL database instance. The working directory is `postgres`.
    
    If no error occurs, the database creation is complete and the rest of this section can be ignored.
    

note

**Note!**

`postgre_create_instance.sh` is a shell script designed to execute a series of SQL scripts to create the necessary database objects required for MediationZone. The SQL scripts executed by this script include:

*   `postgre_user.sql` - Contains the SQL statements to create users and role assignment.
    
*   `postgre_create_tb_tab.sql` - Contains the SQL statement to create a custom tablespace for tables.
    
*   `postgre_create_tb_idx.sql` - Contains the SQL statement to create a custom tablespace for indexes.
    
*   `postgre_create_db.sql` - Contains the SQL statements to create database, assign ownership, configure tablespace settings, and manage connection privileges.
    
*   `postgre_schema.sql` - Contains the SQL statements to create schema and grants the required privileges to the database owner.
    
*   `postgre_schema_mzuser.sql` - Contains the SQL statements to create schema and grants the required privileges to the JDBC user.
    

**Note!**

`postgre_create_instance.sh` is a shell script designed to execute a series of SQL scripts to create the necessary database objects required for MediationZone. The SQL scripts executed by this script include:

*   `postgre_user.sql` - Contains the SQL statements to create users and role assignment.
    
*   `postgre_create_tb_tab.sql` - Contains the SQL statement to create a custom tablespace for tables.
    
*   `postgre_create_tb_idx.sql` - Contains the SQL statement to create a custom tablespace for indexes.
    
*   `postgre_create_db.sql` - Contains the SQL statements to create database, assign ownership, configure tablespace settings, and manage connection privileges.
    
*   `postgre_schema.sql` - Contains the SQL statements to create schema and grants the required privileges to the database owner.
    
*   `postgre_schema_mzuser.sql` - Contains the SQL statements to create schema and grants the required privileges to the JDBC user.
    

**Hint!**

When the instance creation script is executed, a log file in the `/tmp` directory is created that can be used for troubleshooting. The `mz.log` file contains PostgreSQL responses from the database creation. 

4.  If the script fails, cleanup the system before the next try:
    
    1.  Start PSQL:
        
    2.  Remove the Database and Users:
        

If there is a need to change any installation parameter defined in the file `install.xml`, the installation must be restarted from the generation step. See Extract Database Definition Files for PostgreSQL for more information.