Input/Output Data
=================

The agent consumes  `bytearray`  or  `MultiForwardingUDR`  types.

MIM
===

For information about the MIM and a list of the general MIM parameters, see .

Publishes
---------

  

 

**MIM Parameter**

**Description**

_MultiForwardingUDR's FNTUDR_

  

INLINE

This MIM parameter is only set when the agent expects input of `MultiForwardingUDR` type. The MIM value is a string representing the sub path from the output root directory on the target file system. The path is specified by the`fntSpecification` field of the last received `MultiForwardingUDR`. For further information about how to use input of `MultiForwardingUDR` type, see .

This parameter is of the string type and is defined as a  _batch_  MIM context type.

  

_File Transfer Timestamp_

This MIM parameter contains a timestamp, indicating when the target file is created in the temporary directory.

_`File Transfer Timestamp`_  is of the date type and is defined as a  _trailer_  MIM context type.

_Target Filename_

This MIM parameter contains the target filename, as defined in Filename Template.

_`Target Filename`_  is of the string type and is defined as a  _trailer_  MIM context type.

_Target File Size_

This MIM parameter provides the size of the file that has been written. The file is located on the server.

_`Target File Size`_  is of the long type and is defined as a  _trailer_  MIM context type.

_Target Hostname_

This MIM parameter contains the name of the target host, as defined in the Connection tab of the agent.

_`Target Hostname`_  is of the string type and is defined as a  _global_  MIM context type.

_Target Pathname_

This MIM parameter contains the path to the target file, as defined in the Target tab of the agent.

_`Target Pathname`_  is of the string type and is defined as a  _global_  MIM context type.

_Target Username_

This MIM parameter contains the login name of the user connecting to the remote host, as defined in the Connection tab of the agent.

_`Target Username`_  is of the string type and is defined as a  _global_  MIM context type.

_Connection Retries_

This MIM parameter contains the number of connection attempts made.

_`Connection Retries`_  is of the integer type and is defined as a  _batch_  MIM context type.

Accesses

Various resources from the Filename Template configuration to construct the target filename.