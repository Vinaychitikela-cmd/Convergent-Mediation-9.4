The creation of the database must be made by the SAP HANA UNIX user, on the machine where SAP HANA is installed. The SAP HANA UNIX user is assumed to perform the installation steps below.

1.  Create the SAP HANA database instance. The working directory is `saphana`.
    

wide1800\] \[\]\]\]>

**Example - SAP HANA database instance**

The script `./saphana_create_instance.sh` requires special handling for passwords that contain special characters. For example, you must use a backslash ‘\\' to escape the '@’ character in the password above.

If no error occurs, the database creation is now complete, and the rest of this section can be ignored.

note

**Note!**

`saphana_create_instance.sh` is a shell script designed to execute a series of SQL scripts to create the necessary database objects required for MediationZone. The SQL scripts executed by this script include:

1.  `saphana_create_db.sql` - Contains SQL statement to create database.
    
2.  `saphana_users.sql` - Contains SQL statement to create JDBC user.
    

**Note!**

`saphana_create_instance.sh` is a shell script designed to execute a series of SQL scripts to create the necessary database objects required for MediationZone. The SQL scripts executed by this script include:

1.  `saphana_create_db.sql` - Contains SQL statement to create database.
    
2.  `saphana_users.sql` - Contains SQL statement to create JDBC user.
    

**Hint!**

After the instance creation script is executed, there will be a log file in the `/tmp` directory that can be used for troubleshooting. The `mz_db.log` file contains SAP HANA responses from the database creation.

2.  If the script fails, clean up the system before the next try:
    
    1.  Stop DB (this is needed to drop it):
        
    2.  Drop DB:
        

If you need to change any installation parameter defined in the `install.xml`, the installation must be restarted from the generation step. See SAP HANA Preparations for more information. 

**Hint!**  
The SAP HANA audit policy only works for the user ‘`SYSTEM`’ due to the parameter ‘`FOR SYSTEM`’. To use a different user, change ‘`SYSTEM`’ to the desired username. Search “Auditing activity in SAP HANA” in the [https://help.sap.com/docs/](https://help.sap.com/docs/) for more information.