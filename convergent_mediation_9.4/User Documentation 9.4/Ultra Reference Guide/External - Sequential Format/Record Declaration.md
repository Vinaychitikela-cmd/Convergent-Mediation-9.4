To be able to split the incoming data stream into individual records, the record size must be calculated. The record size calculation is managed by the record options `terminated_by`, `static_size`, and `dynamic_size`, and includes the termination character. The different ways to calculate the size are tried in the following order:

1.  If the record is a sub-record (a field of another record) and the parent external field size is specified, this size is used. How field sizes are calculated depends on the external type of the parent record type. A typical case appears if an ASN.1/BER type contains a sequential subtype, in which case the BER size specification is used.
    
2.  If the `static_size` option is specified, this size is used.
    
3.  If the `dynamic_size` option is specified, this value is calculated and used.
    
4.  If the `terminated_by` option is specified, the input stream is scanned until the terminator is found (this implies that no field can contain this terminator since the first occurrence is seen as the end of the UDR). The record size includes the termination character but never takes up more than the total remaining size in the UDR.
    
5.  If everything else fails, an attempt to calculate the size is made by summarizing the total size of all content declarations.
    

terminated\_by
--------------

The function `terminated_by` identifies how a record is terminated. Records can be terminated by a byte constant or EOF (end of file). The constant can be declared numerically (decimal or hexadecimal), or as a plain ASCII char. In the latter case, the literal must be enclosed in quotes.

note

**Note!**

Only one byte is allowed.

**Note!**

Only one byte is allowed.

**Example - Using terminated\_by**

Record termination by constant:

}; external myExternal : terminated\_by(';') { // };\]\]>

Record termination by end of file:

ascii remainingData : dynamic\_size( remaining\_size ); };\]\]>

dynamic\_size
-------------

Binary encodings that vary in size often contain a field with information on their specific length. In these cases, the `dynamic_size` declaration may be used, specifying how to calculate the record size from the values of one or more fields.

**Example - dynamic\_size**

};\]\]>

static\_size
------------

Records of fixed size are declared using `static_size`.

**Example - static\_size**

) { // };\]\]>

identified\_by
--------------

If the `identified_by` option is present, it specifies the condition under which a record of this type is present in the stream. This is used when the input data contains different record types, in which case the decoder uses the `identified_by` expression to evaluate if the data matches the record type.

The condition is also evaluated when deciding whether to use a specific out map during encoding.

**Example - identified\_by**

};\]\]>