To create the necessary tables in the database:

1.  In the `/mysql/bin` directory connect to the database with the following command:
    
    \-h \]\]>
2.  Show existing databases:
    
    show databases;\]\]>
    
    The current databases should be displayed.
    
3.  Create the PCC database:
    
    create database pcc;\]\]>
    
    The PCC database should now be created.
    
4.  Connect to the database:
    
    use pcc;\]\]>
    
    The database should now be changed to pcc.
    
5.  Create the tables by running the scripts `pcc_bucket_mysqlc.sql` and `pcc_config_mysqlc.sql`:
    
    source /pcc\_bucket\_mysqlc.sql; mysql> source /pcc\_config\_mysqlc.sql;\]\]>
6.  verify that the creation has been done by either:
    
    show tables; mysql> describe bucket\_storage; mysql> describe config\_storage;\]\]>
7.  Exit MySQL when you are done:
    
    exit\]\]>