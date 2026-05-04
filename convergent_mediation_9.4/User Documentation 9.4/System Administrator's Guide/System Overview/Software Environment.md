This section describes environment variables that are used and the directories and files that are created at installation. Depending on the type of installation (Platform or Execution Container), there may be less directories and files than listed here.

Environment Variables
=====================

INLINE

The following environment variables are set in `MZ_HOME/bin/mzsh` after installation.

Variable

Description

_JAVA\_HOME_

This environment variable specifies where the JDK is installed.

Example value: `/opt/jdk/jdk-17.0.2`

_MZ\_CONTAINER_

This environment variable specifies the container name.

Example value: `container1`

_MZ\_CONTAINER\_TYPE_

This  environment variable specifies the container type. It is typically not changed.

Example value: `platform`

_MZ\_PLATFORM_

 This property specifies a URL, which contains the IP address or hostname of the Platform Container and the Web Interface port.

When you have entered a hostname and failover occurs, the hostname is retrieved from the DNS enabling reconnection. If you have entered a static IP address as the value of this property reconnection issues may occur if the IP address changes.

The port must be unique for each MediationZone system.

Example value: `http://localhost:9000`

_MZ\_HOME_

This is the directory where the Platform Container or Execution Container container is installed.

Example value: `/opt/mz/container1`

  
You can view and set these environment variables by using the mzsh command topo env. For further information, see [https://infozone.atlassian.net/wiki/spaces/MD93/pages/204646579/topo?atl\_f=content-tree](https://infozone.atlassian.net/wiki/spaces/MD93/pages/204646579/topo?atl_f=content-tree). You may also override these properties in the shell.

MZ\_HOME Directory Structure
============================

MZ\_HOME refers to the installation path of the Platform Container, Execution Container. You must set MZ\_HOME as an environment variable on your system. For further information about how to set this path, see the Installation Instructions.

The directories that are created in MZ\_HOME after a default installation of a Platform Container are described below. When you install an Execution Container, a subset of these directories are created.

 The owner of the files and directories in MZ\_HOME is referred to as `mzadmin` throughout this document.

**Directory**

**Description**

_MZ\_HOME/3pp_

This directory is used for storing files required by third-party software, e g database drivers.

_MZ\_HOME/backup_

This directory contains the backup files produced when performing a **System Backup** task or a **System Import**, see the Desktop User's Guide for further information about these operations. The directory will be created when the first backup is made.

_MZ\_HOME/bin_

This directory contains the commandline tool, mzsh.

You can use the the command line tool to interact with MediationZone and perform system related tasks such as shutdown, startup, imports and exports of configurations, etc. Some Desktop related tasks, such as starting and stopping workflows, are also possible to perform with the commandline tool.

Use the command line tool to start different parts of the system, such as the Platform or an Execution Context. These entities are running in their own Java Virtual Machines and are referred to as Pico processes. Every pico process has its own definition in STR. 

For further information about STR, see System Topology Registry

For further information about the command line tool, see Command Line Tool User's Guide.

_MZ\_HOME/codeserver_

This directory contains all the mzp packages in your installation, as well as any Jar files generated from your APL and Ultra configurations.

note

### Note!

The contents of this directory should not be modified.

### Note!

The contents of this directory should not be modified.

_MZ\_HOME/common_

The `lib` subdirectory contains common libraries that are used by the system. This directory should not be modified.

The `services` subdirectory contains service definitions. This directory should not be modified.

The `config` subdirectory contains the STR data.

note

### Note!

In an Execution Container, any local changes to the files in this directory are overwritten when the Platform is restarted.

### Note!

In an Execution Container, any local changes to the files in this directory are overwritten when the Platform is restarted.

_MZ\_HOME/data_

This directory contains:

*   Configuration data, e g agents, profiles and workflows, associated with each deployment
    
*   User and access group data
    

_MZ\_HOME/desktop_

This directory contains binaries for the Legacy Desktop and the Desktop Launcher.

_MZ\_HOME/documentation_

This directory contains the documentation in PDF format.

_MZ\_HOME/etc_

This directory contains the following files:

*   ESAPI.properties - This file is used by the esapi security 3pp. This file should not be modified.
    
*   mz.license - This file is the MediationZone installation license file.
    
*   mz\_trap\_mib.txt - This file is the MIB definition file that is used by the SNMP trap utility.
    
*   validation.properties - This file is used by the ESAPI Security 3pp. This file should not be modified.
    

_MZ\_HOME/ha_

This directory contains a Jar file, which in turn contains scripts used for high availability installations. For further information, see chapter High Availability Setup.

_MZ\_HOME/lib_

This directory contains the code that is necessary for the non-pico started servers and that is not loaded from the code server, as well as third party code.

The pico-started servers, e g the Desktop and the ECs, executable code will never be fetched from this directory during runtime. The code is instead fetched from the pico cache. The exceptions are the Code Server and pico-start utility, `picostart.jar`, which will obtain their code from this directory.

_MZ\_HOME/log_

This directory contains various logs. If the operating system on the machine where the installation is made provides so-called job control, this directory will contain process identification files (with extension \*`.pid`). With `mzsh`, these may be used in order to identify all processes related to the system execution.

File

Description

`<pico name>.log`

This file contains logs from the various pico processes.

`<pico name>.pid`

Process identification number

`setup-<version>.log`

This file contains logs from the installation script `setup.sh`.

_MZ\_HOME/mzdb_

If Derby is used, this directory is the default location of the the database instance(s).

_MZ\_HOME/pico-cache_

This directory is used by pico processes for caching.

_MZ\_HOME/scripts_

This directory contains user-called scripts and script templates.

_MZ\_HOME/storage_

This directory is the root directory for storage used by the Platform and services. Under the storage directory, the system creates sub-directories as required, which correspond to the services configured in the system.

_MZ\_HOME/tmp_

This is a directory that is used for temporary storage by various subsystems.

_MZ\_HOME/upgrade\_history_

When upgrading or downgrading using `setup.sh` script, the resulting mzp packages of the plist that is made during upgrade/downgrade will be stored in subdirectories to this directory where each version will have its own subdirectory.

Packages for old version when running an upgrade will be stored in:

`$MZ_HOME/upgrade_history/<old version>/plist`

Packages for new version when running a downgrade will be stored in:

`$MZ_HOME/upgrade_history/<new version>/plist`

_MZ\_HOME/web_

This directory contains resources for the user documentation.

_MZ\_HOME/webapps_

This directory contains third-party software that is required to navigate the user documentation.

_MZ\_HOME/webroot_

This directory contains resources for web applications.

_MZ\_HOME/wi_

This directory contains resources for the Web Interface.