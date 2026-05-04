The functions described in this section encode lists, maps, or UDRs to JSON-formatted strings.

22falsedefaultlisttrue

jsonEncodeList
--------------

This function encodes a list to a JSON formatted string.

list)\]\]>

**Parameter**

**Description**

`list`

The list to encode

Returns

A JSON formatted string

jsonEncodeMap
-------------

This function encodes a map to a JSON formatted string.

map)\]\]>

**Parameter**

**Description**

`map`

The map to encode

Returns

A JSON-formatted string

jsonEncodeUdr
-------------

This function encodes a UDR to a JSON formatted string.

**Parameter**

**Description**

`udr`

The UDR to encode.

Returns

A JSON-formatted string.

jsonFormat
----------

This function encodes a value of any type (`any`) into a JSON-formatted string.

**Parameter**

**Description**

`obj`

The object to encode.

Returns

A JSON formatted string.

jsonEncodeNonNullUdr
--------------------

This function encodes a UDR to a JSON formatted string and omitting any fields that contain a null value.

**Parameter**

**Description**

`udr`

The UDR to encode.

Returns

A JSON-formatted string.