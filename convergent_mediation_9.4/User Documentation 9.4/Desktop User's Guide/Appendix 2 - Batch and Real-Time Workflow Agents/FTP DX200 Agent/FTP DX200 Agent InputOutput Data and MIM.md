Input/Output Data
=================

The Input/Output data is the type of data an agent expects and delivers.

The agents consume bytearray types.

MIM
===

For information about the MIM and a list of the general MIM parameters, see .

Publishes
---------

  

 

**MIM Parameter**

**Description**

_Connection Retries_

This MIM parameter contains the number of re-connections, resulting from connection problems, since the last Workflow activation.

_`Connection Retries`_ is of the integer type and is defined as a  _batch_  MIM context type.

_File Creation Timestamp_

This MIM parameter contains a time stamp, that indicates when the file has been created. The value originates from the Data Storage Control File and is expressed in local time.

_`File Creation Timestamp`_  is of the date type and is defined as a  _header_  MIM context type.

_File Retrieval Timestamp_

This MIM parameter contains a time stamp, that indicates when the file transfer starts.

_`File Retrieval Timestamp`_  is of the date type and is defined as a  _header_  MIM context type.

_Source Filename_

This MIM parameter contains the name of the file that is currently being processed, as defined at the source.

_`Source Filename`_  is of the string type and is defined as a  _header_  MIM context type.

_Source File Count_

This MIM parameter contains the number of files that were available to this instance for collection at startup. The value is static throughout the execution of the workflow, even if more files arrive during the execution. The new files will not be collected until the next execution.

_`Source File Count`_ is of the long type and is defined as a  _global_  MIM context type.

_Source Host_

This MIM parameter contains the IP address or hostname of the switch.

_`Source Host`_  is of the string type and is defined as a  _global_  MIM context type.

_Source Username_

This MIM parameter contains the login name.

_`Source Username`_  is of the string type and is defined as a  _global_  MIM context type.

_Source Pathname_

This MIM parameter contains the value of the directory where the control files will be read.

_`Source Pathname`_ is of the string type and is defined as a  _global_  MIM context type.

_Storage Status Byte_

This MIM parameter contains the value of the last byte in the TTSCOF re- cord.

Storage Status Byte is of the int type and is defined as a header MIM context type. 

  

Accesses
--------

The agent itself does not access any MIM resources.