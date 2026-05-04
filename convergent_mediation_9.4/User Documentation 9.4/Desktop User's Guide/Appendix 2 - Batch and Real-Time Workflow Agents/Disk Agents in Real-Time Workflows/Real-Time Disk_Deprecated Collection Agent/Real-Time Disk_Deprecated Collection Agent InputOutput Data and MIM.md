Input/Output Data
=================

The input/output data is the type of data an agent expects and delivers. The agent produces the following UDR types:

*   `FileBegin`
*   `FileEnd`
*   `FileError`
*   `FileSend`

The agent consumes FileEnd types.

MIM
===

For information about the MIM and a list of the general MIM parameters, see .

Publishes
---------

MIM Value

**Description**

_File Counter_

This MIM parameter contains the number of files that have been moved to the temporary directory for processing. The value of this MIM parameter is reset when the workflow is started.

`File Counter` is of the `long` type and is defined as a _global_ MIM context type.

_Source File Path_

This MIM parameter contains the source path of the collected file.

`Source File Path` is of the `string` type and is defined as a _global_ MIM context type.

Accesses
--------

The agent does not access any MIM parameters.