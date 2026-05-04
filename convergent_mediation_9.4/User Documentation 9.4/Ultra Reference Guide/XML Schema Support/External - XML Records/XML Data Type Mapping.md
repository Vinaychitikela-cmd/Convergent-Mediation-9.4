XML data types are automatically mapped to data types in Ultra as follows:

**XML Type**

**Ultra Type**

<integer types>

`Use int types`, except for `long` and `unsignedLong` to map to data types `bigint`.

float

Use float to map to data type float.

double

Use double to map to data type double.

decimal

Use decimal to map to data type bigdecimal.

dateTime

Use dateTime to map to data type date.

anyType

The `AnyType` UDR. See AnyType UDR Type.

<all other types>

Use all other types to map to data type string.

The mapping of the data types also depends on the element attribute `maxOccurs`. When the value of this attribute is greater than 1 (one) or `unbounded`, the mapped field is of list type.

When the element attribute `minOccurs` is 0 (zero), the field is considered optional and can be omitted in the internal format.

Declared attributes are considered mandatory or optional, depending on the `use` attribute:

*   `required` - The field is mandatory.
    
*   `optional` (default) - The field is optional.
    
*   `prohibited` - The use attribute is ignored and the field is optional.
    

**Example - Mapping of element- and attribute types**