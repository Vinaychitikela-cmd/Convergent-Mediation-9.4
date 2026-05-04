Redis Software
==============

Download Redis from [https://redis.io/downloads/](https://redis.io/downloads/) and install according to the Redus documentation: [https://redis.io/docs/latest/operate/oss\_and\_stack/install/install-stack/](https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/) .

Configuring Properties
======================

1.  In each Execution Container, open the `pcc.properties` file, located in the `MZ_HOME/etc` directory, and enter the names of your newly created profiles in the following properties:
    

**Example - mz.pcc.properties**

2.  In the `PCC Config Storage Properties` group, ensure that the property `mz.pcc.config.storage.class` is set to `com.digitalroute.pcc.storage.config.redis.RedisConfigStorage`. 
    
3.  In the `PCC Bucket Storage Properties` group, ensure that the property `mz.pcc.bucket.storage.class` is set to `com.digitalroute.pcc.buckets.storage.redis.RedisBucketStorage.`
    
4.  Save the `pcc.properties` file.
    
5.  In order for the ECs to be able to locate the `pcc.properties` file, you must set the Execution Context property `mz.pcc.properties`.
    
    /pico:/val:config.properties.mz.pcc.properties \]\]>

**Example - mz.pcc.properties**

note

**Note!**

It is important that the `pcc.properties` property file is located in the stated directory in all Execution Containers.

**Note!**

It is important that the `pcc.properties` property file is located in the stated directory in all Execution Containers.

6.  Restart the ECs.
    

For further information about the settings in the Redis profile, see Redis Configuration in PCC System Administration.