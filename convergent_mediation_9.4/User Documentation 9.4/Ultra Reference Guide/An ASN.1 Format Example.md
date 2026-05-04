This appendix shows how incoming ASN.1 records can be encoded into a sequential external format.

An ASN.1 format definition can be pasted directly into an Ultra `asn_block`. Nested structures are saved as they are in the `target_internal` type, however, the nested fields cannot easily be encoded to a different format without using an APL agent (Analysis or Aggregation). In the example, the incoming ASN.1 record is encoded to a sequential record, mapping all the field values to corresponding fields in the sequential format.

Mapping - nested structures to plain, sequential structures - can be accomplished in three ways:

*   By creating a constructed external format definition, that is, where the external record definition consists of sub-externals.
    
*   By extending the `target_internal` with first-level temporary fields, which hold the values of the nested fields to be encoded.
    
*   By creating a new UDR that is populated with values from the incoming nested UDR.
    

Constructed Internal
--------------------

It is possible to encode to a constructed sequential external, that is, an external sequential definition containing other externals to represent the nested fields. The disadvantage with this approach is that it is not possible to mix different-level fields in the produced output record.

external
--------

Name the fields in the outgoing external exactly as in the incoming ASN.1 structure. This allows the use of automatic mapping.

wide1800

in-map and out\_map
-------------------

Automatic mapping considers sub-UDRs as well.

wide1800

decoder and encoder
-------------------

wide1800

Extending the target\_internal
------------------------------

Create an `internal` which holds the nested fields to be mapped to the sequential format. Define a `target_internal` holding both the `asn_block` and the `internal`. The values of the nested fields of the `target_internal` are copied to the fields added with the internal format specification, using APL code.

_Format Definition (shortened):_

wide1800note

**Note!**

All the following fields are declared optional. This is to enable differentiation between an absent value and a zero value (default for `int` type). Thus, if no value is entered it is encoded as empty in output format, as opposed to 0 (zero).

**Note!**

All the following fields are declared optional. This is to enable differentiation between an absent value and a zero value (default for `int` type). Thus, if no value is entered it is encoded as empty in output format, as opposed to 0 (zero).

wide1800note

**Note!**

Since no automatic mapping specifications are given, no named internal types for `SubUDR1` and `SubUDR2` are received. This is not a problem as long as referencing the types directly (for instance in APL) is unnecessary.

**Note!**

Since no automatic mapping specifications are given, no named internal types for `SubUDR1` and `SubUDR2` are received. This is not a problem as long as referencing the types directly (for instance in APL) is unnecessary.

wide1800

A structure of sub-UDRs with the same field names as in the internal mapping is created (that is, the `target_internal` , which has the same structure as the ASN.1 `external`). This only produces a line-based comma-separated output file.

wide1800

  
APL Code:

wide1800

Creating a New UDR
------------------

Create an `internal` for the sequential format, however do not add it to the incoming ASN.1 structure's `target_internal`. Instead for each incoming UDR, create a new UDR and copy the field values from the ASN.1 UDR. The ASN.1 UDR can then be discarded, routing the new internal further.

Internal presentation of the input ASN.1 UDR:

Internal presentation of the output sequential UDR:

APL Code Definition:

wide1800

external
--------

The ASN.1 definition can be copied directly into an Ultra `asn_block` definition. An `external` for the sequential outgoing UDRs is created.

Format Definition (shortened):

wide1800

internal
--------

An `internal`, containing fields matching the external field names, is created to hold the values to be encoded.

wide1800

in\_map and out\_map
--------------------

The incoming `external` is turned into a  `target_internal`, without adding any fields. The internal is mapped to the sequential external format.

wide1800

decoder and encoder
-------------------

wide1800