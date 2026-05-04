externalReferenceGet
--------------------

This function fetches an External Reference value from an external source. For information about External References, see External Reference Profile in the Desktop user's guide.

, < ext ref key >)\]\]>

**Warning!**

If you have a large number of external references, for example, greater than 1000, this may impact the workflow startup and processing. It is therefore recommended that extraction is done using an APL configuration in multiple functions and that extraction is executed in the initialize block of an Analysis agent.

**Example - With a large number of external references**

If you have a large number of external references, the APL configuration may look as shown below:

keyValueMap; void loadStrings1(){ keyValueMap = mapCreate(string, string); mapSet(keyValueMap, "EXT\_VAL1", externalReferenceGet(EXT\_REF, "EXT\_VAL1")); mapSet(keyValueMap, "EXT\_VAL2", externalReferenceGet(EXT\_REF, "EXT\_VAL2")); mapSet(keyValueMap, "EXT\_VAL3", externalReferenceGet(EXT\_REF, "EXT\_VAL3")); mapSet(keyValueMap, "EXT\_VAL4", externalReferenceGet(EXT\_REF, "EXT\_VAL4")); mapSet(keyValueMap, "EXT\_VAL5", externalReferenceGet(EXT\_REF, "EXT\_VAL5")); ... } void loadStrings1000(){ keyValueMap = mapCreate(string, string); mapSet(keyValueMap, "EXT\_VAL1001", externalReferenceGet(EXT\_REF, "EXT\_VAL1001")); mapSet(keyValueMap, "EXT\_VAL1002", externalReferenceGet(EXT\_REF, "EXT\_VAL1002")); mapSet(keyValueMap, "EXT\_VAL1003", externalReferenceGet(EXT\_REF, "EXT\_VAL1003")); mapSet(keyValueMap, "EXT\_VAL1004", externalReferenceGet(EXT\_REF, "EXT\_VAL1004")); mapSet(keyValueMap, "EXT\_VAL1005", externalReferenceGet(EXT\_REF, "EXT\_VAL1005")); ... }\]\]>

It is recommended that you configure an Analysis agent so that extraction is done in the initialize block only extracting the required references for the specific agent, as shown below:

**Parameter**

**Description**

`ext ref profile`:

The External Reference Profile

`ext ref key`:

The External Reference key

Returns

The External Reference value

note

**Note!**

To convert the returned value type from string to another data type, use one of the APL string conversion commands. For further information see Type Conversion Functions

**Note!**

To convert the returned value type from string to another data type, use one of the APL string conversion commands. For further information see [Type Conversion Functions](/wiki/spaces/MD94/pages/352150109/Type+Conversion+Functions)

externalReferenceGetList
------------------------

This function fetches an External Reference value (with value type as List) from an external source. See [https://infozone.atlassian.net/wiki/x/DL38F](https://infozone.atlassian.net/wiki/x/DL38F) in the Desktop user's guide.

externalReferenceGetList (< ext ref profile >, < ext ref key >)\]\]>

**Parameter**

**Description**

`ext ref profile`:

The External Reference profile

`ext ref key`:

The External Reference key

note

**Note!**

The key must have the Value type as List in the profile

**Note!**

The key must have the Value type as List in the profile

Returns

A list of External Reference values

externalReferenceGetMap
-----------------------

This function fetches an External Reference value (with value type as Map) from an external source. See [https://infozone.atlassian.net/wiki/x/DL38F](https://infozone.atlassian.net/wiki/x/DL38F) in the Desktop user's guide.

externalReferenceGetMap (< ext ref profile >, < ext ref key >)\]\]>

**Parameter**

**Description**

`ext ref profile`:

The External Reference profile

`ext ref key`:

The External Reference key

note

**Note!**

The key must have the Value type as Map in the profile.

**Note!**

The key must have the Value type as Map in the profile.

Returns

A map of External Reference key/value pairs