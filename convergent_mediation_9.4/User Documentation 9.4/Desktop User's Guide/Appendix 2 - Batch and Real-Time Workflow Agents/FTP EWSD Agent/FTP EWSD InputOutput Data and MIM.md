Input/output data
=================

This section includes information about the data type that the agent expects and delivers.

The agent consumes bytearray types.

MIM
===

For information about the MIM and a list of the general MIM parameters, see ..

Publishes
---------

  

 

**MIM Parameters**

**Description**

_File Retrieval Timestamp_

This MIM parameter contains a timestamp, that indicates when the file transfer starts.

_`File Retrieval Timestamp`_  is of the date type and is defined as a  _header_  MIM context type.

_Source Filename_

This MIM parameter contains the name of the file that is currently being processed, as defined at the source.

_`Source Filename`_  is of the string type and is defined as a  _header_  MIM context type.

_Source Host_

This MIM parameter contains the IP address or hostname of the switch.

_`Source Host`_  is of the string type and is defined as a  _global_  MIM context type.

_Source Username_

This MIM parameter contains the login name.

_`Source Username`_  is of the string type and is defined as a  _global_  MIM context type.

_CURR-FSIZE_

This parameter is assigned with the value of the corresponding field of the `LIST` command output.

_`CURR-FSIZE`_  is of the string type and is defined as a  _header_  MIM context type.

  

Accesses
--------

The agent itself does not access any MIM resources.

  

BLOCK

  

Next: