This section describes functions that enable use of hash maps.

The following functions for Map described here are:

1

  
mapClear
===========

Removes all entries in a map.

myLittleMap );\]\]>

**Parameter**

**Description**

`myLittleMap`

The map to clear

Returns

Nothing

mapContains
===========

Evaluates if a key is present in a map.

myMap , any myKey );\]\]>

**Parameter**

**Description**

`myMap`

Name of the map to evaluate

`myKey`

The requested key

Returns

`true` or `false`

mapCreate
=========

Creates a new, empty map.

mapCreate ( any myKeyType , any myValueType );\]\]>

**Parameter**

**Description**

`myKeyType`

Defines the data type of the keys in the map

`myValueType`

Defines the data type of the values, associated with the keys in the map

Returns

An empty map

**Example - Using mapCreate**

An example of a map definition, including assignment of the first key/value pair.

myMap = mapCreate( string, int); mapSet( myMap, "Failed", 22 );\]\]>

mapCreateSync
=============

Creates a new, empty synchronized map. This function may be useful for global maps in real time workflows, where the same map may be accessed from several threads at the same time.

mapCreateSync ( any myKeyType , any myValueType );\]\]>

**Parameter**

**Description**

`myKeyType`

Defines the data type of the keys in the map

`myValueType`

Defines the data type of the values, associated with the keys in the map

Returns

An empty map

**Example - Using mapSet**

An example of a map definition, including assignment of the first key/value pair.

mySyncMap = mapCreateSync( int, string); mapSet( mySyncMap, 55, "Successful" );\]\]>

mapCreateOrdered
================

Creates a new, empty ordered map. This function may be useful when the order of keys is of interest.

mapCreateOrdered ( any myKeyType , any myValueType );\]\]>

**Parameter**

**Description**

`myKeyType`

Defines the data type of the keys in the map

`myValueType`

Defines the data type of the values, associated with the keys in the map

Returns

An empty map

**Example - Using mapCreate**

An example of a map definition, including assignment of the first key/value pair.

myOrderedMap = mapCreateOrdered( string, int); mapSet( myOrderedMap, "Key1", 22 ); mapSet( myOrderedMap, "Key2", 45 );\]\]>

mapGet
======

Retrieves the value of a specified key in a map.

myMap , keyType key );\]\]>

**Parameter**

**Description**

`myMap`

The name of the map from which you want to retrieve a value

`key`

The name of the key holding the value to you want to retrieve

Returns

Returns the value associated with the key. The data type of the returned value is the same as the defined value type for the map.

If there is no matching key `mapGet` will return null, false or 0 depending on type.

note

**Note!**

**Using mapGet**

If the map is `map<int,string>`. The return type of "mapGet" will be "string".

**Note!**

**Using mapGet**

If the map is `map<int,string>`. The return type of "mapGet" will be "string".

mapKeys
=======

Returns a list of all keys present in a map. Note that the order of the elements in the list is not defined.

mapKeys(map myMap );\]\]>

**Parameter**

**Description**

`myMap`

The map to fetch all keys from

Returns

An unsorted list of keys according to: \[keyA, keyB, keyX...\] The data type of the list elements is the same data type as defined for the keys in the map.

mapRemove
=========

Removes a key and its corresponding value.

myMap , any myKey );\]\]>

**Parameter**

**Description**

`myMap`

The map to remove a key from

`myKey`

The name of the key to remove

Returns

The value corresponding to the removed key

mapSet
======

Sets or updates a key's associated value.

myMap , any myKey , any myKeyValue );\]\]>

**Parameter**

**Description**

`myMap`

The map to update

`myKey`

The name of the key to set/update

`myKeyValue`

The corresponding value to set/update

Returns

Nothing

mapSize
=======

Returns the number of keys present in a map.

myMap );\]\]>

**Parameter**

**Description**

`myMap`

The map to examine

Returns

The size of the map in terms of number of keys

mapValues
=========

Returns a list of all values present in a map. Note that the order of the elements in the list is not defined.

mapValues(map myMap );\]\]>

**Parameter**

**Description**

`myMap`

The map to fetch all values from

Returns

A list of all values (unsorted):

\[valueA, valueB, valueX...\]. The data type of the list elements is the same data type as defined for the values in the map.