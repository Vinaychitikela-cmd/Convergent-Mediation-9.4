MediationZone can run on various Unix-like systems. It is recommended that the latest patch level is installed for the supported operating system. For further information about the supported environment, see System Requirements. 

File System Permissions
=======================

At installation a Unix user must be created, usually `mzadmin`. This user will execute the installation and later on run the MediationZone instance. The `mzadmin` user must have read/write permissions for the directory MZ\_HOME.

### Note!

Read/write permissions should be restricted to the mzadmin user. Ensure that no other users have read/write permissions for MZ\_HOME.

Environment Variables
=====================

true