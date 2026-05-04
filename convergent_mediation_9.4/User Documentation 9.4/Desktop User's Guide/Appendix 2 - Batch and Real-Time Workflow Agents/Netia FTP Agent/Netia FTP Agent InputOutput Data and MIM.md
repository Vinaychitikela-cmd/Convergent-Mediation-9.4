Input/Output Data
=================

The Input/Output data is the type of data an agent expects and delivers.

The agent produces `bytearray` types.

MIM
===

For information about the MIM and a list of the general MIM parameters, see [MIM](http://infozone.atlassian.net/wiki/spaces/MD92/pages/112263903/Administration+and+Management+in+Legacy+Desktop#AdministrationandManagementinLegacyDesktop-meta_information_model).

Publishes
---------

**MIM Parmeter**

**Description**

_File Retrieval Timestamp_

This MIM parameter contains a time stamp, indicating when the file transfer starts.

_File Retrieval Timestamp_ is of the `date` type and is defined as a _header_ MIM context type.

_Source Filename_

This MIM parameter contains the name of the currently processed file, as defined at the source.

_Source Filename_ is of the `string` type and is defined as a _header_ MIM context type.

_Source Filenames_

This MIM parameter contains a list of file names of the files that are about to be collected from the current collection directory.

### Note!

When the agent collects from multiple directories, the MIM value is cleared after collection of each directory. Then, the MIM value is updated with the listing of the next directory.

_Source Filenames_ is of the `list<any>` type and is defined as a _header_ MIM context type.

_Source File Count_

This MIM parameter contains the number of files that were available to this instance for collection at startup. The value is static throughout the execution of the workflow, even if more files arrive during the execution. The new files will not be collected until the next execution.

_Source File Count_ is of the `long` type and is defined as a _global_ MIM context type.

_Source Files Left_

This parameter contains the number of source files that are yet to be collected. This is the number that appears in the **Execution Manager** in the **Running Workflows** tab in the **Backlog** column.

_Source Files Left_ is of the `long` type and is defined as a _header_ MIM context type.

_Source Files Size_

This parameter provides the size of the file that is about to be read. The file is located on the server.

_Source File Size_ is of the `long` type and is defined as a _header_ MIM context type.

_Source Host_

This MIM parameter contains the name of the host from which files are collected, as defined in the **Source** or **Advanced** tabs.

_Source Host_ is of the `string` type and is defined as a _global_ MIM context type.

_Source Pathname_

This MIM parameter contains the path name, as defined in the **Source** tab.

_Source Pathname_ is of the `string` type and is defined as a _global_ MIM context type.

### Note!

Even if a relative path was defined when configuring the Netia FTP collection agent, (see the section Source Tab in Netia FTP Agent Configuration), for example, `../../data/ftp_in`, the value of this parameter will include the absolute path: `/data/ftp_in`.

_Source Username_

This MIM parameter contains the login user name, as defined in the **Source** tab.

_Source Username_ is of the `string` type and is defined as a _global_ MIM context type.

Accesses
--------

The agent does not itself access any MIM resources.