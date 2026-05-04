Using SAP HANA as a platform database requires some SAP HANA 3PPs that are not bundled. 

note

**Note!**

The latest tested version of JDBC version (ngdbc) is 2.14.9.

**Note!**

The latest tested version of JDBC version (ngdbc) is 2.14.9.

The following steps are applicable when using an SAP HANA database.

1.  Download the SAP HANA JDBC driver.  
    [https://tools.hana.ondemand.com/additional/ngdbc-latest.jar](https://tools.hana.ondemand.com/additional/ngdbc-latest.jar)
    
2.  Store the JDBC driver in a directory that is available on the Platform Container host, such as `mz.3pp.dir`. For more information, see [3pp Properties](https://infozone.atlassian.net/wiki/spaces/MD93/pages/204736101/Additional+Platform+Properties+in+install.xml#3pp-Properties).