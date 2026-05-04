Meta Information Model
----------------------

For information about the MIM and a list of the general MIM parameters, see Administration and Management in Legacy Desktop.

### Publishes

**MIM Parameter**

**Description**

Using Clean Storage

This MIM parameter is used if an inconsistency is detected in the persistent storage and the agent is configured to continue with a clean state. The MIM can be true during the first transaction of an activation but will always be false on the subsequent transactions within the same activation.

`Using Clean Storage`  is of the boolean type and is defined as a _header_ MIM context type.

### Accesses

**MIM Parameter**

**Description**

Source File Count

Received from the collector. This is accessed if Close on Deactivation is enabled.

note

**Note!**

APL offers the possibility of both publishing and accessing MIM resources and values. For a listing of general MIM parameters, see Administration and Management.

**Note!**

APL offers the possibility of both publishing and accessing MIM resources and values. For a listing of general MIM parameters, see [Administration and Management](/wiki/spaces/MD91/pages/23373466/Administration+and+Management+in+Legacy+Desktop).

Debug Events
------------

Debug messages are dispatched in debug mode. During execution, the messages are displayed in the Workflow Monitor.

You can configure Event Notifications that are triggered when a debug message is dispatched. For further information about the debug event type, see Debug Event.