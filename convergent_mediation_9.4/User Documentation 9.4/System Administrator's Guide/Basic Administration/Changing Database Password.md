Use the procedure below to change the password of the users mzadmin and mzowner in Oracle, PostgreSQL and SAP HANA databases.

Note!A prerequisite for this to work properly is that the database is only used by the Platform and not by any configurations. 

1.  Disable all workflow groups, either from the Execution Manager in Desktop, or by using the `mzsh wfdisable` command.  
      
    
2.  Let all batch workflows finish execution.
    
    Note!
    
    Batch workflows containing Inter Workflow agents that do not have the **Deactivate on Idle** check box selected will have to be shutdown manually.
    
      
    
3.  Use the command `mzsh topo get` to list the jdbc parameters.
    
    textEclipse/pico:platform/obj:config.properties.mz.jdbc\]\]>
    
      
    
    Example - List of jdbc parameters
    
      
    
    textEclipse:1521/MZ" } \]\]>
    
      
    
      
    
4.  Use the `mzsh topo set` command to update the password for mzadmin:
    
    textEclipse/pico:platform/val:config.properties.mz.jdbc.password \`mzsh encryptpassword \` \]\]>
    
      
    
    Example - Updating mzadmin password
    
      
    
    textEclipse
    
      
    
      
    
5.  Shut down the platform using the `mzsh shutdown` command.  
      
    
6.  Update the Oracle, PostgreSQL or SAP HANA passwords to correspond to your new mzadmin password.  
      
    
7.  Startup the Platform.  
      
    
8.  Enable all workflow groups and start all workflows again.