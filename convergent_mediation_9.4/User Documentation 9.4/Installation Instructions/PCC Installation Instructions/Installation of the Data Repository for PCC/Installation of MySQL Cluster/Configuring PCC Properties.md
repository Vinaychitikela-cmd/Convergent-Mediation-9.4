The following steps are required in order for MediationZone to connect to MySQL Cluster:

1.  Copy the following files from located in the `/[MYSQLDIR]/lib/mysql` folder in \[CZ\], to the `/usr/lib` directory in each \[EZ\]:  
    \- libndbclient.so  
    \- private/libcrypto.so.3  
    \- private/libssl.so.3
    
    and ensure the subdirectory in the path is retained.
    

**Hint!**

Use the property `java.library.path` on container level to set a different directory than `/usr/lib`. Replace <MYSQLDIR> with the home directory of the MySQL Cluster installation. The path must be added to the default value, `MZ_HOME/common/lib/native`, which is set on cell level.

/val:common.java.library.path '${mz.home}/"common/lib/native:/lib/mysql"' \]\]>

2.  Once installed, the `pcc.properties` file, located in the $`MZ_HOME/etc` folder in \[EC\] , needs to be edited to connect to the host and port of the Management Node. Configure the following properties:
    

**Property**

**Description**

_mz.pcc.storage.lock.timeout_

The default value of this property is 3000 ms. It is recommended to also set the MySQL Cluster parameter **TransactionInactiveTimeout** to 3000 ms to avoid timeout errors due to locked database records.

_mz.pcc.storage.mysqlc.database_

This property should contain the name of the database created, e g `pcc`.

_mz.pcc.storage.mysqlc.host_

This property should contain the host name of the Management Node. If more than one Management Node is being used, comma separated host names should be specified.

_mz.pcc.storage.mysqlc.port_

This property should contain the port of the Management Node process, e g `1186`.

_mz.pcc.config.storage.class_

This property should be set to `com.digitalroute.pcc.storage.config.mysqlc.MySQLClusterStorage`.

_mz.pcc.bucket.storage.class_

This property should be set to `com.digitalroute.pcc.buckets.storage.mysqlc.MySQLClusterBucketStorage`.

In order for the Execution Context to be able to locate the `pcc.properties` file, the Execution Context property mz.pcc.properties must be set in the STR:

/pico:/val:config.properties.mz.pcc.properties \]\]>

**Example - Setting mz.pcc.properties**

note**Note!**

It is important that the `pcc.properties` property file is located in the stated directory on all the Execution Containers. **Note!**

It is important that the `pcc.properties` property file is located in the stated directory on all the Execution Containers. 

3.  Restart the ECs.