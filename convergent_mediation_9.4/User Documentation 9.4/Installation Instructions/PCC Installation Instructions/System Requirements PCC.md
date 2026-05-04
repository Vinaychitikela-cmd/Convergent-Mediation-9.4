The following system requirements need to be met in order to install the Policy and Charging Control.

true

Network
=======

It is recommended that you have at least 1 GB of Ethernet. Additional switches and network cards are required for a High Availability configuration. See High Availability in PCC for further information.

Storage
=======

The Policy and Charging Control solution has been designed to run with local disk storage.

Other Requirements
==================

*   Two machines assigned to \[CZ\].
    
*   Two machines assigned to the \[EZ\].
    
*   For Couchbase - three machines assigned to \[DR\]. 
    
*   For MySQL Cluster - two machines assigned to \[DR\].
    
*   All machines running the same OS.
    
*   SSHdeamon installed and running on all machines.
    

note**Note!**

Sharing is only supported for the software installed when used for application failover. No runtime data, e.g. data provided in the Data Repository, should use shared storage, e.g. NFS. **Note!**

Sharing is only supported for the software installed when used for application failover. No runtime data, e.g. data provided in the Data Repository, should use shared storage, e.g. NFS.