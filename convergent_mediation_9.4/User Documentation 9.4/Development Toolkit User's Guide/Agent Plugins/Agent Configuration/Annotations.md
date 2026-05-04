Annotations are used to specify the needed attributes on type and field level attributes for the configuration objects. See Configuration Object Example for the full example used for illustration below.

Class Level Annotations
-----------------------

Configuration objects handles serialization through the normal  `DRStorable` data serialization interface (see Data Serialization), but the actual implementation is handled automatically through reflection. Therefore a `DRStorableId` should be specified and also a version parameter in the `DRConfigTypeInfo` annotation. The `section` parameter is a field level parameter and is described below.

Field Level Annotations
-----------------------

Configuration fields are defined through normal Java beans semantics. This means that by defining a get and a set method a field is defined. In the example above a field named `directory` is defined. Configuration fields have a number of additional attributes that can be set through the `DRConfigFieldInfo` annotation

**Parameter**

**Description**

title

Short human-readable title. This is what is used in the workflow table heading. If it is not set, the field name is used as default.

description

Longer human-readable description.

section

The section name that should be used for the field in the workflow table. If the section parameter is defined in the `DRConfigTypeInfo` annotation, this is used as default if not specified on the field level.

newLineAllowed

Set as true for "large" text fields where newlines should be allowed in GUI interactions.

since

To handle automatic upgrades from old versions of the configuration object, this should be specified whenever new fields are added for a new version.

level

If it should only be allowed to set this field on the template level, then the level should be set to `DRConfigFieldLevel.TEMPLATE`. This should be done in cases where for example configuration controls the output type of the agent.

layoutOrder

Specify the order between fields in the GUI. Any fields with the order specified will be put in that order. The default is alphabetical order.

maxValue

The maximum allowed value. Only applicable to numeric fields.

minValue

The minimum allowed value. Only applicable to numeric fields.