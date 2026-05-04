XML Schema Constructs not Supported
-----------------------------------

The following XML schema constructs are not supported in UFDL:

*   list type
    
*   `complexType` is defined as an extension of a `simpleType`
    
*   `group`
    
*   nullable declarations
    
*   `include`
    
*   `redefine`
    
*   `substitutionGroup`
    

Validation against XML Schema Definition
----------------------------------------

XML input data is not fully validated against the XML Schema Definition, so you must ensure that your data is correct. For example, if `maxOccurs` is set to `1 (one)` you must ensure that the element does not occur more than once.

Support Limitations for Union and Restrictions
----------------------------------------------

*   Range restrictions are added to the following predefined types: `byte`, `short`, `unsignedByte`, `unsignedShort`, `nonPositiveInteger`, `nonNegativeInteger`, `positiveInteger`, and `negativeInteger`. Range restrictions for the types that exceed the `integer` range, such as `long`, are not supported when using the `union` type and `restrictions`.
    
*   Only `string` and `integer` types can be used as base in restrictions, for example, `integer`, `byte`, `short`, `positiveInt`.
    
*   A union can only be referred to via a `ref` to an element, not via a `type`.
    
*   The following restrictions are not supported: `fractionDigits`, `totalDigits`, and `whiteSpace`.