Input/Output Data
=================

The agent consumes bytearray or `MultiForwardingUDR` types.

MIM
===

For information about the MIM and a list of the general MIM parameters, see Administration and Management in Legacy Desktop.

Publishes
---------

**MIM Value**

**Description**

_File Transfer Timestamp_

This MIM parameter contains a timestamp, indicating when the target file was created in the temporary directory.

`File Transfer Timestamp` is of the date type and is defined as a _trailer_ MIM context type.

_MultiForwardingUDR's FNTUDR_

This MIM parameter is only set when the agent expects input of `MultiForwardingUDR` type. The MIM value is a string representing the sub path from the output root directory on the target file system. The path is specified by the `fntSpecification` field of the last received `MultiForwardingUDR`. For further information on using input of `MultiForwardingUDR` type, refer to HDFS Forwarding Agent Configuration.

This parameter is of the string type and is defined as a _batch_ MIM context type.

_Target Filename_

This MIM parameter contains the name of the target filename, as defined in **Filename Template**.

`Target Filename` is of the string type and is defined as a _trailer_ MIM context type.

_Target Pathname_

This MIM parameter contains the path to the output directory, as defined in the **HDFS** tab.

`Target Pathname` is of the string type and is defined as a _global_ MIM context type.

Accesses
--------

This MIM parameter contains various resources from the **Filename Template** configuration that are accessed to construct the target filename.