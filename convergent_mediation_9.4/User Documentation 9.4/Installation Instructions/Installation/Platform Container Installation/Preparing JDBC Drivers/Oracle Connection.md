The following steps are applicable when using an Oracle database. For configuration of Oracle RAC, skip to Oracle RAC Connection.

1.  Go to the Oracle JDBC driver download page: [https://www.oracle.com/database/technologies/appdev/jdbc-downloads.html](https://www.oracle.com/database/technologies/appdev/jdbc-downloads.html).
    
2.  Download the JDBC driver (`ojdbc<version>.jar`) for Oracle database that is compatible with the supported JDK version and Oracle database version stated in [https://infozone.atlassian.net/wiki/x/szD8F](https://infozone.atlassian.net/wiki/x/szD8F).
    
3.  Store the JDBC driver in a directory that is available on the Platform Container host, such as `mz.3pp.dir`. See Additional Platform Properties in install.xml for more information.
    

If you are using Oracle 19c, it is recommended that you set the property `jvmargs.args` to `-Djava.security.egd=file:///dev/urandom` for all pico instances that are expected to open connections towards Oracle. The jdbc driver has performance using `/dev/urandom`.