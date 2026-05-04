The following functions for Type Comparison described here are:

1

instanceOfinstanceOf
====================

Returns `true` if the value is of the specified type.

**Parameter**

**Description**

`myValue`

The value to evaluate. Can be of any type, even primitive types.

`myType`

Any type to evaluate against

Returns

`true` or `false`

**Example - Using instanceOf**

You can use variables of the types list and map in `myValue`, but the the contained types are not tested. In order to avoid confusion, it is recommended to always use any as a contained type in the `myType` argument.

**Example - Using instanceOf with a contained type in the myType argument**

myMap = mapCreate(int, string); list myList = listCreate(string); // The expressions below are evaluated to true, // since the contained types are not tested. if ( instanceOf( myMap, map) ) { debug("This is a map."); } if ( instanceOf( myList, list) ) { debug("This is a list."); } }\]\]>