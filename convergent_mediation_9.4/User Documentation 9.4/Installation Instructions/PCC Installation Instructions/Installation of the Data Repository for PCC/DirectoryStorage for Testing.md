For testing purposes, you can store the data repository locally on the Execution Zone. If you use this setup, you can only have one Execution Zone since the data is not shared.

To use `DirectoryStorage`, you must edit the `pcc.properties` file.

1.  Select a directory where `DirectoryStorage` will store its data by editing the following:
    
2.  Configure the properties `mz.pcc.config.storage.class` and `mz.pcc.bucket.storage.class:`
    
3.  Save the `pcc.properties` file.
    
4.  In order for the ECs to be able to locate the `pcc.properties` file, you must set the Execution Context property `mz.pcc.properties`.
    
    }'\]\]>

**Example - Setting mz.pcc.properties**

Since buckets are stored in memory with this setup, the bucket data will be lost if ECs are restarted.

This setup must not be used in production.