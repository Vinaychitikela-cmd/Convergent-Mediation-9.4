Input/Output Data
=================

The input/output data is the type of data an agent expects and delivers.

The agent produces bytearray types.

MIM
===

For information about the MIM and a list of the general MIM parameters, see ..

Publishes
---------

The agent publishes the following MIMs:

  

 

**MIM Parameter**

**Description**

_File Retrieval Timestamp_

This MIM parameter contains a timestamp, indicating when the file transfer starts.

_`File Retrieval Timestamp`_  is of the date type and is defined as a  _header_  MIM context type.

_Source Filename_

This MIM parameter contains the **Filename**, merged with an automatic generated file sequence number of five (5) digits (00001-99999).

_`Source Filename`_  is of the string type and is defined as a  _header_  MIM context type.

_Source Host_

This MIM parameter contains the **Host Name**.

_`Source Host`_  is of the string type and is defined as a  _header_  MIM context type.

_Source User Name_

This MIM parameter contains the **User Name**.

_`Source User Name`_  is of the string type and is defined as a  _header_  MIM context type.

  

Accesses
--------

The agent does not itself access any MIM resources.