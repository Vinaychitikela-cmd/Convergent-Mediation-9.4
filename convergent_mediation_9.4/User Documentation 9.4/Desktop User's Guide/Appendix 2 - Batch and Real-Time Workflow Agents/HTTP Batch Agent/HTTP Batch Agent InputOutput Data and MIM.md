Input/Output Data
=================

The input/output data is the type of data an agent expects and delivers.

The agent produces `bytearray` types.

MIM
===

For information about the MIM and a list of the general MIM parameters, see Administration and Management in Legacy Desktop.

Publishes
---------

**MIM Parameter**

**Description**

_Source URL_

This MIM parameter contains the full absolute URL to the resource that is being collected.

_Source Filename_

This MIM parameter contains the filename from the URL Path-part. In case the URL points to a directory (a path that ends with a slash) then an empty string is returned.

_Source File Count_

If Index Based Collection is enabled this MIM parameter contains the number of files that will be collected from the index, otherwise it returns 1.

_Source Files Left_

This MIM parameter contains the number of files remaining to be collected.

_File Retrieval Timestamp_

This MIM parameter contains the time when the HTTP file retrieval started.

Accesses
--------

The agent does not access any MIM resources.