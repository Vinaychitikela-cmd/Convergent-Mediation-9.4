Data sent between agents in workflows is either represented as UDRs (Usage Detail Records) or as raw data. Raw data is sent as bytearrays, while UDRs are to be treated as individual records.

Due to the various formats of incoming data, the system does not provide any hardcoded formatting rules. Instead, it provides the Ultra subsystem where nearly any format may be defined and handled using the Ultra Format Definition Language (UFDL). Such definitions will automatically compile into classes, implementing the `DRUDR` interface. In addition, the DTK provides the possibility of coding such classes directly in Java.

_DRUDR_

UDR related classes are located in the package `com.digitalroute.devkit.drudr.`

DRUDR
=====

UDRs developed using the DTK must extend the `DRAbstractUDR` class, which uses Java reflection to implement all `DRUDR` methods, except for the actual field data manipulation. A `DRUDR` class is intended to be a data carrier, and thus it will require methods for setting and retrieving user defined values, as it walks its way through a workflow. Such values are referred to as fields.

By implementing method names prefixed with the `get_` and/or `set_` keywords, the UDR subsystem uses Java reflection mechanisms to obtain information about available fields, such as their access type and data type. `DRUDR`s contain a list of possible error codes that may be useful if UDRs are routed to ECS. Error codes may be added using `addErrorCode`, examined via `getErrorCodes` and removed by `clearErrors`. Finally, a description of the UDR Type and its fields may be obtained using `getDRUDRDesc`.

Ex**ample - Creating a UDR**

A UDR is created to contain the three fields: `name`, `age` and `isChild`. It is not the variable names but the method names that determine the field names. The `isChild` field will not be possible to populate since it does not have a `set_` method.

The above UDR class can be instantiated and used as follows from DTK code:

or used as follows in APL code:

The Ultra format system allows the definition of nested UDRs. That is, for instance, a UDR within another UDR. Addressing fields in such UDRs is done by so called qualified names where a dot (".") separates each level.

For a `DRUDR` plugin example, see:

`com.digitalroute.devkit.examples.udr.*`

DRUDRDesc
=========

The `DRUDRDesc` class contains information about a specific UDR Type. An instance of this class may be obtained from a `DRUDR` and a list of all available UDR Types in the system from the `DREnvironment`. The class offers methods such as `getFields`, which returns a list of `DRUDRField` instances that describe each field.

`DRUDRDesc` extends the `DRUDRType` class, where each returned field's type may be examined. A returned field could be a primitive field but also a nested UDR (`DRUDRDesc`), a list (`DRUDRListDesc`), a map (`DRUDRMapDesc`), a table (`DRUDRTableType`), or a byte array (`DRUDRRawDataDesc`).

The system automatically creates `DRUDRDesc` instances for all UDRs defined in the system.

DRUDRField
==========

A `DRUDRField` represents an element within a UDR. The `getFieldName` method returns the element name and `getType` returns the type of the element. The returned type could be a primitive field, such as a string or integer, but also a composite type, such as another `DRUDRDesc` or any other `DTUDRType` subtype.

If traversing a nested `DRUDRDesc`, the returned field's type has to be examined and if it is of type `DRUDRDesc`, further examination needs to be performed.

DRUDRType
=========

To be able to support type validation and automatic code generation, MediationZone implements a type description system that is separate from standard Java class handling. The base class for all type descriptions is `DRUDRType`, and various UDR types are described by subclasses of `DRUDRDesc`.

The following table lists the available types, their type descriptions, and the runtime implementation classes.

**MediationZone Type**

**Type Description**

**Java Object Type**

any

`DRUDRType.PT_ANY()`

Object

bigint

`DRUDRType.PT_BIGINT()`

BigInteger

bitset

`DRUDRType.PT_BIT_SET()`

DRBitSet

boolean

`DRUDRType.PT_BOOLEAN()`

Boolean

byte

`DRUDRType.PT_BYTE()`

byte

bytearray

`DRUDRRawDataDesc`

byte\[\]

char

`DRUDRType.PT_CHAR()`

char

date

`DRUDRType.PT_DATE()`

DRDate

float

`DRUDRType.PT_FLOAT()`

float

double

`DRUDRType.PT_DOUBLE()`

double

int

`DRUDRType.PT_INT()`

int

ipaddress

`DRUDRType.PT_IPADDRESS()`

DRIPAddress

long

`DRUDRType.PT_LONG()`

long

short

`DRUDRType.PT_SHORT()`

short

string

`DRUDRType.PT_STRING()`

String

table

`DRUDRTableType`

DRTable

list type

`DRUDRListDesc`

DRList

map type

`DRUDRMapDesc`

Map

General UDR type

`DRUDRDesc`

DRUDR subtype

DevKit UDR type

`DRUDRClassDesc`

DRAbstractUDR subclass