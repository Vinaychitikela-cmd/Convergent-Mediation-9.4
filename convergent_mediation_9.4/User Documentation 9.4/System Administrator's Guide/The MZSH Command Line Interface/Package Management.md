This section describes different ways of managing MediationZone related packages by using the Command Line tool and by using the Java Command Line tool.

Removing Packages
=================

The following `mzsh` command can be used for deleting a specific package. The command assumes that you have started `mzsh` interactively.

\> premove \]\]>

The command should only be used by system administrators with authority to maintain the MediationZone software.

### Example - Removing a package

If you want to remove the XFER\_X25 package, enter:

\> premove XFER\_X25\]\]>

The following line will be displayed while the package is being removed:

After a package has been removed, the Platform and Execution Contexts may have to be stopped and restarted. If a removed package contained a bootstrap class, a cache error message will be displayed. The corresponding bootstrap class must be removed from the STR before the pico instance can be restarted.

Package Management Tool
=======================

All `.mzp` files provide a built in management tool. It is executed in a Unix shell by running the following command:

\]\]>

Management Arguments

The added `<management argument>` controls the execution of the packages. Currently there are seven different arguments; Create, Extract, Help, Install, Patch , Provides and Query.

Create
------

Creates the database definitions needed for a package. If no database definitions are needed, the response will be:

.\]\]>

The following is an example of a `create` command syntax.

`Unpacking database/oracle/packages/archiving/oracle_tables.sql...done`  
`Unpacking database/oracle/packages/archiving/oracle_grants.sql...done`  
`Unpacking database/oracle/packages/archiving/oracle_synonyms.sql...done`

### Note!

If the file `install.xml` file is not available in the current directory, the environment variable MZ\_HOME must be set.

Extract
-------

Adds any package parameters to `install.xml` in the current directory. If this file does not exist, it will be created.

Help
----

Displays help for the given argument or a help session about all arguments.

Install
-------

Performs an installation of the selected package. This command is only used when making a new installation.

### Note!

Some packages, e g core, require that `install.xml` file is available in the current directory when you use the `install` command.

The following is an example of an `install` command syntax.

### Example - Installing a package

Patch
-----

The `patch` argument is used to perform a patch installation of packages, generally used for upgrading the system, and if necessary, perform patch only specific operations on the system.

note

### Note!

The command should be executed in the directory where the new package is present. The following is an example of a command using the `patch` argument.

### Note!

The command should be executed in the directory where the new package is present. The following is an example of a command using the `patch` argument.

.mzp patch \\ mzadmin/\]\]>

In order for the changes to take effect after the command has been executed, some components including the upgraded item may have to be restarted. This could include the Desktop user interface, the Platform, the Execution Contexts and the workflows.

Provides
--------

Describes the components that the stated package will install.

Query
-----

This argument will make a query about the existence of a specific package in the installed system.

If the queried package is already installed or if the last version is not present, a message stating this will be displayed. 

### Example - Querying a package

note

### Note!

If the `install.xml` file is not available in the current directory, the environment variable MZ\_HOME must be set.

### Note!

If the `install.xml` file is not available in the current directory, the environment variable MZ\_HOME must be set.

Adding or Updating Packages
===========================

During upgrade or addition of new packages, the `mz.license` file must be available in the directory specified by the platform property  `mz.license.file`. If this property is not set, the license file must be stored in the `$MZ_HOME/etc` directory.

If new packages are added, the new license file must be copied to the "license" directory before the installation.

The addition/upgrade process consists of three steps:

1.  Create all database definitions needed for a package using the `create` argument.
    
2.  Log in as database administrator and execute the corresponding `sql` files.
    
3.  Install the package using the `install` argument.