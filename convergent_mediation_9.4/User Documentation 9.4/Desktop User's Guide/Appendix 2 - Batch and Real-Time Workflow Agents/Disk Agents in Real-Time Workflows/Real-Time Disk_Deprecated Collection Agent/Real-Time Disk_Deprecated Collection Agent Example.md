This section contains information about how to download and run an example workflow configuration (real-time) that contains a Disk\_Deprecated collection agent. The agent collects a file and decodes its records, stored in ASCII CSV format. The Analysis agent in the workflow generates debug output based on the contents in the file.

The example includes the following: 

*   MediationZone configuration ([disk\_collection\_real\_time.zip](/wiki/download/attachments/205655331/disk_collection_real_time.zip?version=1&modificationDate=1714130300826&cacheVersion=1&api=v2))
    
*   Input file ([INFILE-01](/wiki/download/attachments/205655331/INFILE-01?version=1&modificationDate=1714130303165&cacheVersion=1&api=v2))
    

Follow these steps to install and run the example:

1.  Copy the downloaded files to `/opt/disk_coll_rt_example` on an EC host.
    
2.  Create the subdirectory `in`.
    
3.  Copy the file `INFILE-01` to `in`.
    
4.  Open the System Importer and select in `/opt/disk_coll_rt_example/disk_collection_real_time.zip`. Import all configurations.
    
5.  Start the workflow.