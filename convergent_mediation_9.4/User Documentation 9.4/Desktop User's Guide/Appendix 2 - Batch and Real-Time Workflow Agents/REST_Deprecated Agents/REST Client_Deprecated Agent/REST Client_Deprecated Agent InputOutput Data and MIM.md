Input/Output Data
=================

The Input/Output data is the type of data an agent expects and delivers.

The REST Client\_Deprecated agent receives and produces `RESTCycleUDR` types.

MIM
===

For information about the MIM and a list of the general MIM parameters, see Administration and Management in Legacy Desktop.

Publishes
---------

**MIM Value**

**Description**

_Oustanding Requests_

This MIM parameter contains the number of outstanding requests that the agent is handling. The value of this MIM parameter is reset when the workflow is started.

`Oustanding Requests` is of the `long` type and is defined as a _global_ MIM context type.

_Timeouts_

This MIM parameter contains the number of timeout errors that have occurred.

`Timeouts` is of the `long` type and is defined as a _global_ MIM context type.

Accesses
--------

The agent does not access any MIM parameters.